# Actividad 2.3
Daniel Ruán Aguilar - A01731921

En este reporte se desarrolla la actividad 2.3, que consta de usar algún servicio de cómputo en la nube que permita usar como sistema operativo linux, en este caso se usa la herramienta google cloud con el sistema operativo Ubuntu. En este servidor creado se ejecutarán las actividades que se realizaron durante el curso en las que está involucrado OpenMP.

Posteriormente se comparará los resultados de la computadora que se usó previamente para programar las actividad, con respecto al servidor que se tiene en operación.

## Configuración del servicio solicitado

Primero se ingresó a la página https://cloud.google.com, en esta página me creé una cuenta con el procedimiento típico de ingresar correo, datos personales y método de pago.

![image](https://user-images.githubusercontent.com/93226207/202885045-772dd6ec-afe1-4b3b-b0ea-e64dd3964d29.png)


![image](https://user-images.githubusercontent.com/93226207/202884980-0a319094-527e-49f0-880b-fc34d1a388b0.png)

![image](https://user-images.githubusercontent.com/93226207/202885015-4164a207-4240-4bac-80f4-0a14bc89b9f1.png)

Ya con mi cuenta creada, se selecciona activar la máquina virtual, lo cual tardará unos minutos por ser la primera vez.

![image](https://user-images.githubusercontent.com/93226207/202885107-38ddad89-78e8-48e4-85c5-fa4ffaa80708.png)

Para habilitar la maquina virtual se selecciona "compute engine" y luego en la ventana "instancias VM" se podrá crear una instancia al darle click en "crear instancia".

Ya con la instancia, se selecciona las características deseadas, en este caso se escoge características minimalistas con fines de experimentación, donde solo se ocupa 1 núcleo compartido y 2GB de memoria en el tipo de maquina e2-small.

![image](https://user-images.githubusercontent.com/93226207/203163823-1ede7948-f281-49eb-a7da-221dfb79201e.png)

En el disco de arranque se selecciona el sistema operativo Ubuntu y no se habilita el el tráfico HTTP ni HTTPS ya que no se utilizará por el momento algún servicio web. 

![image](https://user-images.githubusercontent.com/93226207/203163991-1ae1ea2a-cf2d-4537-b15c-a67b0847bc9f.png)

Para crear la computadora en la nube se selecciona SSH > Abrir en la ventana del navegador.

![image](https://user-images.githubusercontent.com/93226207/203164977-c0779774-85ae-4a97-b10d-56c2e2a9fd93.png)

Ya con la terminal en otra ventana, se utiliza el comando "sudo apt-get install gcc" y "Y" cuando pregunte si queremos continuar con la instalación. Esto para instalar en compilador de C.

![image](https://user-images.githubusercontent.com/93226207/203165616-82d46292-1767-4b14-8d25-d6709ed5426c.png)

Después de la instalación de GCC, ya se puede descargar archivos en la sección "subir archivo" para copilarlos, ejecutarlos y obtener los resultados buscados.








