

# dell-optiplex-3090mff-opencore

OpenCore para macOS Sonoma (14.4.1) en Dell OptiPlex 3090 MFF

## Tutoriales

- [Guía OpenCore para 7080MFF Hackintosh](https://www.jianshu.com/p/d7cfaae60509)
- [3dudu/dell-optiplex-7080-hackintosh-opencore](https://github.com/3dudu/dell-optiplex-7080-hackintosh-opencore)
- [Broadcom-wifi-back-on-macOS-Sonoma-by-OCLP](https://perez987.github.io/Broadcom-wifi-back-on-macOS-Sonoma-by-OCLP/)

## Hardware

- CPU: Intel Comet Lake i5 10500T
- Chipset: Intel Q470
- Memoria: 8G DDR4 2666 \* 2
- iGPU: UHD 630
- SSD: KINGSTON SNVS500G
- Audio: ALC256
- Ethernet: Intel I219-LM
- Inalámbrico / BT: BCM94360CS2 

`EFI` para Wi-Fi Intel [aquí](https://github.com/Aaron9466/dell-optiplex-3090mff-opencore/tree/intel_wifi)

## Estado

### Funcionando

-   HWP
-   Suspensión
-   iGPU con HiDPI
-   Ethernet
-   Wi-Fi
-   Bluetooth
-   Audio

## BIOS

|Ajuste|Valor|
|----|---|
|System Configuration → Integrated NIC | Habilitado |
|System Configuration → SATA Operation | AHCI |
|Security → PTT Security/PTT On | Deshabilitado |
|Secure Boot → Secure Boot Enable | Deshabilitado |
|Secure Boot → Secure Boot Mode | Modo Auditoría |
|Intel SGE → SGX | Deshabilitado |
|Performance → Intel SpeedStep | Habilitado |
|Performance → C-States Control | Habilitado |
|Performance → Turboost | Habilitado |
|Performance → HyperThread Control | Habilitado |
|Power Management → Intel Speed Shift Technology | Habilitado |
|Power Management → Deep Sleep Control | Deshabilitado |
|Power Management → USB Wake Support | Deshabilitado |
|Power Management → Wake on LAN/WLAN | Solo LAN |
|Power Management → Block Sleep | Deshabilitado |
|POST Behavior → Fastboot | Mínimo |
|Virtualization Support → Virtualization | Habilitado |
|Virtualization Support → VT For Direct I/O | Deshabilitado |
|Advanced configurations → ASPM | Automático |

## Consideraciones

- Seguí principalmente [Guía OpenCore para 7080MFF Hackintosh](https://www.jianshu.com/p/d7cfaae60509) para preparar el `EFI` tanto para la instalación como para el entorno de uso diario.
- Modifique la BIOS para deshabilitar CFG Lock y habilitar DVMT.

## Post-instalación

Habilitar Wi-Fi de Broadcom
- descargar e instalar [OpenCore-Patcher.app](https://github.com/dortania/OpenCore-Legacy-Patcher/releases)
- abrir OpenCore-Patcher.app
- ejecutar Post-Install Root Patch

No podrás obtener actualizaciones del sistema a menos que reviertas los parches raíz y habilites `SIP`

## Actualizaciones
- 2024/03/31 Corrección del problema de apagado mediante el uso del parche ACPI de OpenCore (_PTS TO ZPTS) y SSDT-SHUTDOWN.aml
- 2024/03/30 Actualización de OC a 0.9.9; compatible con Sonoma 14.4.1
- 2022/09/06 Actualización de OC a 0.8.4; Adaptación de la tarjeta de red inalámbrica `BCM94360CS2`
