# Script

## Script.script

Requísitos de configuración: `script_path`

Dependencias: ninguna

Script.script es un módulo oficial destinado a ejecutar programas o disparar Scripts definidos por el usuario 

Script.script.exec

Ejecuta el programa o Script definido en script_path mediante el método os.system de Python.
Ejemplo de configuración:

    ...
    fail_test = Script.script.exec
    fail_test_script_path = /opt/honeycheck/scripts/zenity_print_fail.sh
    ...

Por defecto HoneyCheck incorpora una serie de Scripts ubicados en la carpeta scripts.

Los Scripts incorporados son:

    zenity_print_fail.sh -> Utilizando la utilidad Zenity lanza una ventana indicando los servidores DHCP encontrados.
    zenity_prink_pass.sh -> Utilizando la utilidad Zenity lanza una ventana indicando que todo parece correcto.
