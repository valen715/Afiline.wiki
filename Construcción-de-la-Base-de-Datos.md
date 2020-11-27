# Script de la base de datos
***
-- phpMyAdmin SQL Dump
-- version 4.8.4
-- https://www.phpmyadmin.net/
--
-- Host: bdeyprjjssssxar8vhre-mysql.services.clever-cloud.com:3306
-- Generation Time: Nov 27, 2020 at 12:07 AM
-- Server version: 8.0.15-5
-- PHP Version: 7.2.34

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `bdeyprjjssssxar8vhre`
--

-- --------------------------------------------------------

--
-- Table structure for table `Egresos`
--

CREATE TABLE `Egresos` (
  `id` int(8) UNSIGNED NOT NULL,
  `id_usuario` int(8) UNSIGNED DEFAULT NULL,
  `nombre` varchar(64) DEFAULT NULL,
  `valor` decimal(15,2) DEFAULT NULL,
  `fecha` date DEFAULT NULL,
  `createdAt` datetime NOT NULL,
  `updatedAt` datetime NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `Egresos`
--

INSERT INTO `Egresos` (`id`, `id_usuario`, `nombre`, `valor`, `fecha`, `createdAt`, `updatedAt`) VALUES
(1, 1, 'Pago de papá', '1500000.00', '2020-11-12', '2020-11-24 19:07:15', '2020-11-24 19:07:15'),
(2, 1, 'arriendo', '1200000.00', '2020-11-13', '2020-11-24 19:08:22', '2020-11-24 19:08:22'),
(3, 2, 'Putitos', '2000000.00', '2020-11-27', '2020-11-26 03:20:42', '2020-11-26 03:20:42'),
(4, 2, 'El agua', '60000.00', '2020-11-30', '2020-11-26 03:26:47', '2020-11-26 03:26:47');

-- --------------------------------------------------------

--
-- Table structure for table `Ingresos`
--

CREATE TABLE `Ingresos` (
  `id` int(8) UNSIGNED NOT NULL,
  `id_usuario` int(8) UNSIGNED DEFAULT NULL,
  `nombre` varchar(64) DEFAULT NULL,
  `valor` decimal(15,2) DEFAULT NULL,
  `fecha` date DEFAULT NULL,
  `createdAt` datetime NOT NULL,
  `updatedAt` datetime NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `Ingresos`
--

INSERT INTO `Ingresos` (`id`, `id_usuario`, `nombre`, `valor`, `fecha`, `createdAt`, `updatedAt`) VALUES
(1, 1, 'Generación E', '1500000.00', '2020-11-10', '2020-11-24 19:06:14', '2020-11-24 19:06:14'),
(2, 1, 'Mensualidad mamá', '200000.00', '2020-11-05', '2020-11-24 19:10:04', '2020-11-24 19:10:04'),
(3, 1, 'Pago que me debían', '150000.00', '2020-11-13', '2020-11-24 19:10:04', '2020-11-24 19:10:04'),
(4, 2, 'Putitas', '1800000.00', '2020-11-20', '2020-11-26 03:20:25', '2020-11-26 03:20:25'),
(5, 2, 'Las chelas', '20000.00', '2020-11-30', '2020-11-26 03:26:31', '2020-11-26 03:26:31'),
(6, 2, 'Gastos ', '60000.00', '2020-11-27', '2020-11-26 03:28:42', '2020-11-26 03:28:42'),
(7, 2, 'Arriendo', '800000.00', '2020-11-15', '2020-11-26 15:02:28', '2020-11-26 15:02:28');

-- --------------------------------------------------------

--
-- Table structure for table `Usuarios`
--

CREATE TABLE `Usuarios` (
  `id` int(8) UNSIGNED NOT NULL,
  `nombre_completo` varchar(64) COLLATE utf8_unicode_ci DEFAULT NULL,
  `ocupacion` varchar(64) COLLATE utf8_unicode_ci DEFAULT NULL,
  `numero` varchar(20) COLLATE utf8_unicode_ci DEFAULT NULL,
  `usuario` varchar(64) COLLATE utf8_unicode_ci DEFAULT NULL,
  `contrasena` char(60) COLLATE utf8_unicode_ci DEFAULT NULL,
  `createdAt` datetime NOT NULL,
  `updatedAt` datetime NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

--
-- Dumping data for table `Usuarios`
--

INSERT INTO `Usuarios` (`id`, `nombre_completo`, `ocupacion`, `numero`, `usuario`, `contrasena`, `createdAt`, `updatedAt`) VALUES
(1, 'juan', 'programador', '+57 3204625118', 'fercho123', '$2a$10$n68kS9fzMw8w4rsLLE2SK.my.jsfPhbMHb40nY83xf8porUMmhkZS', '2020-11-24 19:04:08', '2020-11-24 19:04:08'),
(2, 'Maicol Morales', 'Estudiante', '3166357254', '3Morales', '$2a$10$P0/2rrx.WKq4NgRrGO76leKqxfEanfUJEfTSl0z9/rhpbdr2iv0C6', '2020-11-26 03:19:33', '2020-11-26 03:19:33'),
(3, 'Apolo', 'Gato', '+57 3984027648', 'apolo123', '$2a$10$k.p1l8sW5EMPtDkA0n5VCOxF3vI7uuJtVAZn/.1wPbKAQTRiA2Wfm', '2020-11-26 03:20:20', '2020-11-26 03:20:20'),
(4, 'Valentina Restrepo', 'Estudiante', '3217281317', 'Valen175', '$2a$10$gjN/BLWCTzfJWr3jmth0SuKaqYW8atsF.HG8hOz0JkwncM1GxseEq', '2020-11-26 03:23:02', '2020-11-26 03:23:02'),
(5, 'Maira Morales', 'Estudiante', '3182607132', 'Maleja', '$2a$10$vykKNCcIJx7c6H3dIl3GOeNLLyE61qw6mZTBk5IntjnniUIjFMz52', '2020-11-26 04:06:11', '2020-11-26 04:06:11'),
(6, 'Santiago Estiven Mesa Mesa', 'Estudiante', '+57 3218054622', 'Mesita', '$2a$10$vfmyGrh4I599YeZkH9NyqOItqK3CJwBa7o4iF2xXPONnMdMTOz3ku', '2020-11-26 05:36:26', '2020-11-26 05:36:26'),
(7, 'Bill Clinton', 'Astronauta', '+57 8759289376', 'astronautachan', '$2a$10$.qXdTJclcysimv6/VRYhIefDy8gzajqKoDYvEhkUVVyZZGxcWK9yu', '2020-11-26 05:46:49', '2020-11-26 05:46:49');

--
-- Indexes for dumped tables
--

--
-- Indexes for table `Egresos`
--
ALTER TABLE `Egresos`
  ADD PRIMARY KEY (`id`),
  ADD KEY `id_usuario` (`id_usuario`);

--
-- Indexes for table `Ingresos`
--
ALTER TABLE `Ingresos`
  ADD PRIMARY KEY (`id`),
  ADD KEY `id_usuario` (`id_usuario`);

--
-- Indexes for table `Usuarios`
--
ALTER TABLE `Usuarios`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `usuarios_usuario_numero` (`usuario`,`numero`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `Egresos`
--
ALTER TABLE `Egresos`
  MODIFY `id` int(8) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=5;

--
-- AUTO_INCREMENT for table `Ingresos`
--
ALTER TABLE `Ingresos`
  MODIFY `id` int(8) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=8;

--
-- AUTO_INCREMENT for table `Usuarios`
--
ALTER TABLE `Usuarios`
  MODIFY `id` int(8) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=8;

--
-- Constraints for dumped tables
--

--
-- Constraints for table `Egresos`
--
ALTER TABLE `Egresos`
  ADD CONSTRAINT `Egresos_ibfk_1` FOREIGN KEY (`id_usuario`) REFERENCES `Usuarios` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `Ingresos`
--
ALTER TABLE `Ingresos`
  ADD CONSTRAINT `Ingresos_ibfk_1` FOREIGN KEY (`id_usuario`) REFERENCES `Usuarios` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
