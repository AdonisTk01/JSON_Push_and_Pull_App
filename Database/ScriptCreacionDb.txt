CREATE DATABASE ContabilidadDB;
GO

USE ContabilidadDB;
GO

CREATE TABLE Asientos (
    Id INT PRIMARY KEY IDENTITY,
    NumeroAsiento VARCHAR(20) UNIQUE,
    Descripcion VARCHAR(200),
    Fecha DATE,
    Cuenta VARCHAR(100),
    TipoMovimiento VARCHAR(10),
    Monto DECIMAL(18,2)
);
GO
