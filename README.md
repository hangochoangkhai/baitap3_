# Quản lý Cầm đồ
# Sinh viên thực hiện:Hà Ngọc Hoàng Khải
# Giảng viên hướng dẫn: Đỗ Duy Cốp
# Công cụ: SQL Server 2025, VS Code.

## Mô tả dự án
Hệ thống quản lý thông tin khách hàng, hợp đồng cầm đồ và tự động hóa trạng thái nợ xấu bằng Trigger.

[btvn03_script.sql](https://github.com/user-attachments/files/27644413/btvn03_script.sql)

-- =============================================
-- 1. KHỞI TẠO MÔI TRƯỜNG
-- =============================================
USE master;
GO

-- Xóa database cũ nếu đang bị kẹt (Fix lỗi Msg 3702)
IF EXISTS (SELECT * FROM sys.databases WHERE name = 'QuanLyCamDo')
BEGIN
    ALTER DATABASE QuanLyCamDo SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE QuanLyCamDo;
END
GO

CREATE DATABASE QuanLyCamDo;
GO

USE QuanLyCamDo;
GO

-- =============================================
-- 2. TẠO CẤU TRÚC BẢNG (Nhiệm vụ 2)
-- =============================================
CREATE TABLE KhachHang (
    MaKH INT PRIMARY KEY IDENTITY(1,1),
    HoTen NVARCHAR(100) NOT NULL,
    DienThoai VARCHAR(15),
    DiaChi NVARCHAR(255)
);
GO

CREATE TABLE HopDong (
    MaHD INT PRIMARY KEY IDENTITY(1,1),
    MaKH INT FOREIGN KEY REFERENCES KhachHang(MaKH),
    NgayVay DATETIME DEFAULT GETDATE(),
    TienGoc DECIMAL(18,2),
    Deadline1 DATETIME, -- Hạn tính lãi
    Deadline2 DATETIME, -- Hạn thanh lý tài sản
    TrangThai NVARCHAR(50) DEFAULT N'Đang vay'
);
GO

CREATE TABLE TaiSan (
    MaTS INT PRIMARY KEY IDENTITY(1,1),
    MaHD INT FOREIGN KEY REFERENCES HopDong(MaHD),
    TenTS NVARCHAR(100),
    GiaTriDinhGia DECIMAL(18,2),
    TrangThaiTS NVARCHAR(50) DEFAULT N'Đang cầm cố'
);
GO

-- Bảng Log theo dõi dòng tiền (Nhiệm vụ 4 - Tránh mất dấu vết tài chính)
CREATE TABLE LogGiaoDich (
    MaLog INT PRIMARY KEY IDENTITY(1,1),
    MaHD INT FOREIGN KEY REFERENCES HopDong(MaHD),
    NgayTra DATETIME DEFAULT GETDATE(),
    SoTienTra DECIMAL(18,2),
    GhiChu NVARCHAR(255)
);
GO

-- =============================================
-- 3. THỦ TỤC ĐĂNG KÝ HỢP ĐỒNG (Nhiệm vụ 3)
-- =============================================
CREATE PROCEDURE sp_RegisterContract
    @TenKH NVARCHAR(100),
    @SDT VARCHAR(15),
    @SoTienVay DECIMAL(18,2),
    @SoNgayVay INT
AS
BEGIN
    SET NOCOUNT ON;
    BEGIN TRANSACTION;
    BEGIN TRY
        INSERT INTO KhachHang (HoTen, DienThoai) VALUES (@TenKH, @SDT);
        DECLARE @NewKH INT = SCOPE_IDENTITY();

        -- Thiết lập Deadline 1 (ví dụ: 15 ngày) và Deadline 2 (nợ xấu sau 30 ngày)
        INSERT INTO HopDong (MaKH, TienGoc, Deadline1, Deadline2)
        VALUES (@NewKH, @SoTienVay, DATEADD(day, @SoNgayVay, GETDATE()), DATEADD(day, @SoNgayVay + 30, GETDATE()));
        
        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        ROLLBACK TRANSACTION;
        THROW;
    END CATCH
END;
GO

-- =============================================
-- 4. QUẢN LÝ TRẠNG THÁI TỰ ĐỘNG (Trigger - Nhiệm vụ 5)
-- Lưu ý: GO phải đứng trước CREATE TRIGGER để tránh lỗi Msg 111
-- =============================================

-- Trigger 1: Tự động chuyển sang nợ xấu khi quá Deadline 1
CREATE TRIGGER trg_AutoBadDebt ON HopDong AFTER UPDATE AS
BEGIN
    UPDATE HopDong SET TrangThai = N'Quá hạn (nợ xấu)' 
    FROM HopDong HD JOIN inserted i ON HD.MaHD = i.MaHD
    WHERE GETDATE() > HD.Deadline1 AND HD.TrangThai = N'Đang vay';
END;
GO

-- Trigger 2: Chuyển tài sản sang thanh lý khi quá Deadline 2
CREATE TRIGGER trg_AutoLiquidation ON HopDong AFTER UPDATE AS
BEGIN
    UPDATE TaiSan SET TrangThaiTS = N'Sẵn sàng thanh lý'
    FROM TaiSan TS JOIN HopDong HD ON TS.MaHD = HD.MaHD
    JOIN inserted i ON HD.MaHD = i.MaHD
    WHERE GETDATE() > HD.Deadline2 AND HD.TrangThai = N'Quá hạn (nợ xấu)';
END;
GO

-- =============================================
-- 5. CHÈN DỮ LIỆU TEST & KIỂM TRA KẾT QUẢ
-- =============================================
EXEC sp_RegisterContract N'Nguyễn Văn A', '0912345678', 5000000, 15;
EXEC sp_RegisterContract N'Trần Thị B', '0987654321', 10000000, 10;
GO

-- Kiểm tra dữ liệu
SELECT * FROM KhachHang;
SELECT * FROM HopDong;
SELECT * FROM TaiSan;
