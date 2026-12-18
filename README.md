# GymFit Manager — Distribución e Instalación

**Autor/a:** Eloy Jiménez Medina   
**Enlace de descarga del instalador:** [Descargar GymFitManager-Setup.exe (GitHub Releases)](https://github.com/ejm0005/di-t11-instalador-eloy-reiniciado/releases/tag/version-final)  
**JAR firmado:** `[distribution/gymfit_eloy_firmada.jar]`

---

## 1. Firma digital (`jarsigner`)

El JAR ejecutable se firmó con la herramienta `jarsigner` usando un *keystore* propio y un alias, sin subir al repositorio ni contraseñas ni el archivo *keystore*.

* **Keystore:** almacén protegido donde se guardan las claves privadas y los certificados digitales usados para firmar el código.
* **Alias:** nombre que identifica una entrada concreta (par clave privada y certificado) dentro del *keystore*.
* **Fichero `.SF` (Signature File):** archivo dentro de `META-INF/` que contiene los resúmenes (hashes) de las entradas del manifiesto y del propio `MANIFEST.MF`.
* **Fichero `.DSA`:** bloque de firma digital en `META-INF/` que guarda la firma criptográfica del `.SF` (generada con la clave privada) junto con el certificado público para verificar el JAR.

---

## 2. Paquete Linux (`checkinstall`)

Se copia el JAR firmado (`gymfit_eloy_firmada.jar`) en una carpeta en Linux y se ejecuta `checkinstall` para generar el paquete `.deb`, indicando metadatos como nombre `gymfit-manager`, versión `1.0`, resumen y arquitectura `amd64`, copiando el artefacto a la ruta `/opt/gymfit-manager/`.

| Comando | Qué hace |
| :--- | :--- |
| `sudo dpkg -i paquete.deb` | Instala el paquete `.deb` local en el sistema (no resuelve automáticamente dependencias de repositorios). |
| `sudo apt-get remove nombre-paquete` | Desinstala el programa y sus binarios, conservando los archivos de configuración. |
| `sudo apt-get clean` | Elimina los paquetes `.deb` descargados en la caché local de APT (`/var/cache/apt/archives/`) para liberar espacio. |
| `sudo apt-get purge nombre-paquete` | Desinstala el paquete y borra también sus archivos de configuración. |

---

## 3. Capturas del asistente, instalación, ejecución y desinstalación

### Asistente de instalación:  
![Seleccionar archivo](capturas/1seleccionar.png)  
![Licencia](capturas/2licencia.png)  
![Ruta](capturas/3ruta.png)  
![Acceso](capturas/4acceso.png)  
![Instalar](capturas/5instalar.png)  
![Esperar](capturas/6esperar.png)  
![Instalación](capturas/7fininstalacion.png)  
### Aplicación funcionando:  
![En ejecución](capturas/8programa.png)  
### Desinstalación:  
![Click en desinstalar](capturas/9clickdesinstalar.png)  
![Confirmar desinstalación](capturas/10confirmar.png)  
![Desinstalación de GymFit Manager](capturas/11desinstalado.png)

---

## 4. Uso de IA
Solo he usado la IA para resloover dudas en el proceso de Inno Setup y sus configuraciones, y para estructurar el README.