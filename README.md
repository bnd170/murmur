# Murmur

Dictado por voz para Windows y Linux que no sale de tu ordenador: pulsas un atajo, hablas y el texto se escribe en la ventana donde estabas.

Aquí están los instaladores. **[Descarga la última versión](https://github.com/bnd170/murmur/releases/latest)**

## Windows 11

Abre `Murmur-…-setup.exe`. No pide permisos de administrador. Windows avisará de que no conoce al editor, porque el instalador no está firmado: «Más información» y «Ejecutar de todas formas».

## Debian, Ubuntu y derivados

Hace falta Ubuntu 24.04, Debian 13 o posterior.

```bash
sudo apt install ./murmur_*_amd64.deb
```

## La primera vez

Murmur descarga el modelo de voz: 0,7 GB, o unos 2,7 GB en Windows con una gráfica NVIDIA. Después funciona sin internet.

Para empezar a dictar y para terminar, pulsa `Ctrl+Mayús+Espacio`.

## Versiones nuevas

Murmur avisa cuando hay una. Instálala encima: se conservan los ajustes, las órdenes y el modelo de voz.

El modelo es [Parakeet TDT 0.6B V3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3), de NVIDIA, con licencia CC-BY-4.0.
