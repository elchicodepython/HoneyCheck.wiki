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
    fail_test_script_path = /opt/honeycheck/scripts/zenity_print_fail.py
    ...

