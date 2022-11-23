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

## Actividad 1.1 

En esta actividad era programar el calculo de pi con paralelización variando el número de threads.

**Código**

```C
#include <stdio.h>
#include <omp.h>
static long num_pasos=1000000000;
double paso;
#define NUM_THREADS 100
void main(){
 int i, nthreads;
 double pi, sum[NUM_THREADS], t1, t2, tiempo;
 paso=1.0/num_pasos;
 omp_set_num_threads(NUM_THREADS);
 t1 = omp_get_wtime();
#pragma omp parallel
{
  int i, id, nthrds;
  double x;
  id = omp_get_thread_num();
  nthrds = omp_get_num_threads();
  if (id==0) nthreads=nthrds;

  for (i=id, sum[id]=0.0;i<num_pasos;i=i+nthrds){
    x=(i+0.5)*paso;
    sum[id]+=4.0/(1.0+x*x);
  }
 }
 for (i=0,pi=0.0;i<nthreads;i++){
   pi+=sum[i]*paso;
 }
   t2=omp_get_wtime();
   tiempo=t2-t1;
   printf("pi = (%lf)\n",pi);
   printf("tomo (%lf) segundos\n", tiempo);
}
```

En un principio cuando se ejecutó en mi laptop con un número de pasos=1000000000 y con 4 threads se obtuvo lo siguiente:

![image](https://user-images.githubusercontent.com/93226207/203168525-ef06e086-3e80-49f3-9ca0-35c7226c933e.png)

Cuando se ejecutó en la maquina virtual con la misma cantidad de threads y pasos, disminuyó el tiempo.

![image](https://user-images.githubusercontent.com/93226207/203168075-db563800-6944-46d9-a25b-02ed6f43c586.png)

Con 20 threads en mi equipo:

![image](https://user-images.githubusercontent.com/93226207/203170664-3ddd4685-c0e5-44f9-8a8a-cb9fbe561197.png)

Con 20 threads en la máquina virtual:

![image](https://user-images.githubusercontent.com/93226207/203170635-ad127fb6-badc-44fc-8f85-710a6ba68a3a.png)

Con 100 threads en mi equipo:

![image](https://user-images.githubusercontent.com/93226207/203171766-df5b3688-385b-47e1-b2e3-bc13b3d65814.png)


Con 100 threads en la máquina virtual:

![image](https://user-images.githubusercontent.com/93226207/203171609-f1088809-326d-4dca-907e-5dcdb00f43b9.png)

Como se puede ver en la laptop entre más se incrementaba el número de threads el cambio en el tiempo es más notorio y con la máquina virtual entre más threads disminuye pero con muy poca diferencia.

Este es el resultado de la graficación del número de threads vs los segundos que le
toma ejecutarse el programa en mi computadora.

![image](https://user-images.githubusercontent.com/93226207/203219035-a57cb0ed-4f13-42d7-99b8-94e714fc6996.png)

Con mayor número de threads, el tiempo de ejecución disminuye.

Este es el resultado de la graficación del número de threads vs los segundos que le toma ejecutarse el programa en la máquina virtual.

![image](https://user-images.githubusercontent.com/93226207/203219739-201c6e1a-7c03-48c6-86d0-49222f4ee845.png)

Como se puede ver, es menos notorio el cambio en el tiempo y está más cerca de mantenerse constante con diferentes número de threads, pero de igual manera, con mayor número de threads, el tiempo de ejecución disminuye muy sutilmente.


## Actividad 1.2

En esta actividad se usa paralelización a nivel de tareas en C para determinar el número óptimo de puntos a calcular para la solución numérica de ecuaciones diferenciales de primer orden en un rango determinado creando archivos txt.

**Código:**
```C
#include <stdio.h>
#include <omp.h>
#include <math.h>
#define NUM_THREADS 6

   FILE *fptr;
   FILE *fptr1;
   FILE *fptr2;
   FILE *fptr3;
   FILE *fptr4;
   FILE *fptr5;
   void iteracion(int N,FILE *fptr);
   int N;


int main()
{  omp_set_num_threads(NUM_THREADS);
  //double t[N][NUM_THREADS],w[N][NUM_THREADS];
  double t1;
  double t2;
  double tiempo;

   fptr=fopen("Euler_n_0.txt","w");
   fptr1=fopen("Euler_n_1.txt","w");
   fptr2=fopen("Euler_n_2.txt","w");
   fptr3=fopen("Euler_n_3.txt","w");
   fptr4=fopen("Euler_n_4.txt","w");
   fptr5=fopen("Euler_n_5.txt","w");
t1 = omp_get_wtime();
   #pragma omp parallel
{
     #pragma omp sections
    {
       #pragma omp section
         iteracion(100,fptr);//20//2000900
       #pragma omp section
         iteracion(200,fptr1);//200//2000400
       #pragma omp section
         iteracion(400,fptr2);//2000//2000700
       #pragma omp section
         iteracion(800,fptr3);//20000//2000800
       #pragma omp section
         iteracion(1600,fptr4);//200000//2000500
       #pragma omp section
         iteracion(3200,fptr5);//2000000//2000100
   }
}

t2=omp_get_wtime();
tiempo=t2-t1;
printf("tomo (%lf) segundos\n", tiempo);
   fclose(fptr);
   fclose(fptr1);
   fclose(fptr2);
   fclose(fptr3);
   fclose(fptr4);
   fclose(fptr5);
   return (0);}
void iteracion(int N, FILE *fptr)
{
      double h;
      double t[N][NUM_THREADS],w[N][NUM_THREADS];
      int i;
      double w0=0.5,a=0,b=2;
      h=(b-a)/N;
      w[0][omp_get_thread_num()] = w0;
      t[0][omp_get_thread_num()] = a;
      for(i = 1;i<N;i++){
          t[i][omp_get_thread_num()]=a+(h*i);
	  //y'=1+t^2-y
          w[i][omp_get_thread_num()]=w[i-1][omp_get_thread_num()]+h*(1+t[i-1][omp_get_thread_num()]*t[i-1][omp_get_thread_num()]-w[i-1][omp_get_thread_num()]);
              fprintf(fptr, "%f\t %f\n", t[i][omp_get_thread_num()], w[i][omp_get_thread_num()]);
          }
 }

```
Primero se hicieron varias pruebas en mi equipo para ambas ecuaciones dando diferentes tiempos:

![image](https://user-images.githubusercontent.com/93226207/203445464-772bb982-3d5f-42e7-9201-30c466c95bdb.png)


Para la ecuación 1: 𝑦′ = 1 + 𝑡^2 − 𝑦 

Con 

Thread 1: 80

Thread 2: 85

Thread 3: 82

Thread 4: 83

Thread 5: 84

Thread 6: 86

Al ejecutarlo en mi computadora dio el siguiente tiempo:

![image](https://user-images.githubusercontent.com/93226207/203444806-5146e49e-6707-4d3c-96c9-c7376b300a8b.png)

Y en la máquina virtual dio como resultado lo siguiente:

![image](https://user-images.githubusercontent.com/93226207/203195929-8e477f4b-758c-4f88-b7e7-7cd01acd6185.png)


Con 

Thread 1: 100

Thread 2: 200

Thread 3: 400

Thread 4: 800

Thread 5: 1600

Thread 6: 3200

Al ejecutarlo en mi computadora dio el siguiente tiempo:

![image](https://user-images.githubusercontent.com/93226207/203445024-1e8d4d39-db81-49e9-933c-84a1df4c8a27.png)

Y en la máquina virtual dio como resultado lo siguiente:

![image](https://user-images.githubusercontent.com/93226207/203197900-ed0cbd00-cc45-4784-8315-d6c220748d4c.png)

Para la ecuación 2: 𝑦′ = 4 − 𝑡^2 + 𝑦

Con 

Thread 1: 20000

Thread 2: 20005

Thread 3: 20002

Thread 4: 20003

Thread 5: 20004

Thread 6: 20006

Al ejecutarlo en mi computadora dio el siguiente tiempo:

![image](https://user-images.githubusercontent.com/93226207/203445120-c7d6929c-7a03-4208-8ba7-7ac976a8d585.png)

Y en la máquina virtual dio como resultado lo siguiente:

![image](https://user-images.githubusercontent.com/93226207/203196075-756e833b-1696-4452-98c0-c7e8d3324f61.png)

Con 

Thread 1: 10000

Thread 2: 10500

Thread 3: 10200

Thread 4: 10300

Thread 5: 10400

Thread 6: 10600

Al ejecutarlo en mi computadora dio el siguiente tiempo:

![image](https://user-images.githubusercontent.com/93226207/203445273-72e1e9cc-e0af-4535-879d-b8b3d342760e.png)

Y en la máquina virtual dio como resultado lo siguiente:

![image](https://user-images.githubusercontent.com/93226207/203198042-f3ffb280-8d88-428e-9bb1-9feeeef16e6d.png)

Para esta actividad se consideraba que en la computadora se tienen otras aplicaciones abiertas y en segundo plano que puede llegar a afectar el tiempo de ejecución, pero con la maquina virtual esto se descarta, sólo se está ejecutando el programa y por eso el tiempo disminuye.

## Actividad 2.1

Este tercera actividad desarrolla un programa en C que usa OpenMP y realiza el efecto espejo con imágenes de 2000 pixeles por lado, en la cual se define la repartición de tareas entre los threads.

El uso de Threads ayudó emplear el paralelismo de tareas en un fuerte modelo de hardware acoplado, lo cual permitió la interacción entre tareas en paralelo (simultáneo), en este caso se trató de la rotación y el cambio de color de las imágenes bmp.

La cantidad de threads se fue probando para obtener la mejor nitidez de las imágenes, si se definía un mayor número de threads se empezaba a distorsionar la ilustración, pero con **3 threads** fue la cantidad ideal, ya que se realizaba correctamente la paralelización y se apreciaba mejor la imagen.

**Código:**

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>
#define quantity 3 //NUM_THREADS



void rotated_img(){
  double t1, t2, tiempo;
  t1 = omp_get_wtime();
  char frst[16];
  snprintf(frst, 16, "bmp%i.bmp", omp_get_thread_num()+2); //archivo de entrada
  char scnd[16];
  snprintf(scnd, 16, "img_rot%i.bmp", omp_get_thread_num()+2); //archivo de salida

  long ancho, alto;
  unsigned char r, g, b;
  unsigned char* ptr;

  FILE *fptr_h; fptr_h=fopen(frst,"rb");
  FILE *fptr_w; fptr_w=fopen(scnd,"wb");

  unsigned char xx[54];
  int cuenta = 0;
  for(int i=0; i<54; i++) {
    xx[i] = fgetc(fptr_h);
    fputc(xx[i], fptr_w);   //se crea nueva imagen (head)
  }

  ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
  alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];

  ptr = (unsigned char*)malloc(alto*ancho*3* sizeof(unsigned char));

  while(!feof(fptr_h)){
    b = fgetc(fptr_h);
    g = fgetc(fptr_h);
    r = fgetc(fptr_h);

    unsigned char pixel = 0.21*r+0.72*g+0.07*b;

    ptr[cuenta] = pixel; //b
    ptr[cuenta+1] = pixel; //g
    ptr[cuenta+2] = pixel; //r

    cuenta +=3;

  }

  for(int i=0; i<alto-1; i++){
    for(int j=(ancho*3); j>2; j-=3){ //pixeles
      fputc(ptr[(ancho*i*3)+j+1+162], fptr_w);
      fputc(ptr[(ancho*i*3)+j+2+162], fptr_w);
      fputc(ptr[(ancho*i*3)+j+3+162], fptr_w);
    }
  }


  fclose(fptr_h);
  fclose(fptr_w);

   t2=omp_get_wtime();
   tiempo=t2-t1;
   printf("tomo (%lf) segundos\n", tiempo);

}

int main(){
  #pragma omp parallel
  omp_set_num_threads(quantity);
    rotated_img(); //se llama a la función
}

``` 

**Ejecución en la máquina virtual**

Debido al espacio, se importó a la maquina virtual únicamente 2 imágenes bmp de 2000x2000 para hacer la prueba

![image](https://user-images.githubusercontent.com/93226207/203174681-78de419d-e683-4fa1-b897-39769d3fadb3.png)

Después de ejecutar el código en la máquina virtual, se puede ver el tiempo que requirió con la cantidad ideal que se probó de threads para la paralelización (tres).

Y con el comando "ls" se verifica que se crearon los archivos dentro de la carpeta (img_rot#.bmp).

![image](https://user-images.githubusercontent.com/93226207/203190497-3e1ca355-2288-4eb7-a4cc-6c14f67c165d.png)

**Ejecución en mi computadora**

Para poderse comparar el tiempo con la máquina virtual (M.V.), también se probó con dos imágenes, de esta manera haría el mismo trabajo que la M.V.

![image](https://user-images.githubusercontent.com/93226207/203597604-b547bc7a-b4df-4fc5-91b6-055e439a3766.png)

![image](https://user-images.githubusercontent.com/93226207/203600630-b3b73e7c-0e6c-49a5-8a1a-f5e47f2c70e5.png)

![image](https://user-images.githubusercontent.com/93226207/203600703-6d22d469-8e69-4787-ae42-ba536201f38e.png)

Una vez más, el tiempo es menor y óptimo en la máquina virtual al procesar dos imágenes 2000x2000.

## Actividad 2.2

En esta última actividad, se usaron imágenes para realizar el efecto de desenfoque, en el programa se paraleliza la tarea y poder obtener el tiempo de ejecución.

**Código:**

```C++
/*
Actividad 2.2, efecto blurring
*/
#include <string>
#include <iostream>
#include <cmath>
#include <vector>
#include <omp.h>
#define NUM_THREADS 100 //cantidad de procesos (threads)
using namespace std;

//función que crea el filtro (Matriz)
int filter_matrix(unsigned char* imagen, long ancho, long alto, int posicion, int filterSize)
{
     int prom = 0;
	 int fila = 0;
	 int p_vt = 0;
	 int pixel = 0;

   for (int i = -filterSize; i <= filterSize; i++)
	 {
      p_vt = posicion + i * ancho;
      if (p_vt  >= 0 && p_vt <= alto*ancho)
			{
         fila = (int)(p_vt / ancho);
         for (int j = -filterSize; j <= filterSize; j++)
				 {
            pixel = p_vt + j;

            if (pixel >= (fila * ancho) && pixel <= ((fila + 1) * ancho - 1))
						{
               prom += imagen[pixel];
            }
         }
      }
   }
   prom = prom / (pow((2 *filterSize  + 1),2));
   return prom;
}

//función para aplicar desenfoque a la imagen
void blurring(int filterSize, int num)
{
   double tm1, tm2, time;
   tm1 = omp_get_wtime();
   FILE *inputImage, *outputImage, *reads;
   string in = "input" + to_string(num) + ".bmp";
   inputImage = fopen(in.c_str(),"rb");          //input
   string out = "output" + to_string(num) + "blur" + ".bmp";
   outputImage = fopen(out.c_str(),"wb");    //output
   long width;
   long height;
   unsigned char b, g, r;

   unsigned char xx[54];
   for(int i=0; i<54; i++)
	 {
   	xx[i] = fgetc(inputImage);
   	fputc(xx[i], outputImage);
   }

   width = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
   height = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];

   unsigned char* originalVec = (unsigned char*)malloc(width*height*3*sizeof(unsigned char));
   unsigned char* blurVec  = (unsigned char*)malloc(width*height*3*sizeof(unsigned char));
   unsigned char* original_G  = (unsigned char*)malloc(width*height*sizeof(unsigned char));
   unsigned char* original_R = (unsigned char*)malloc(width*height*sizeof(unsigned char));
   unsigned char* original_B = (unsigned char*)malloc(width*height*sizeof(unsigned char));
   unsigned char* blurGreen = (unsigned char*)malloc(width*height*sizeof(unsigned char));
   unsigned char* blurRed = (unsigned char*)malloc(width*height*sizeof(unsigned char));
   unsigned char* blurBlue = (unsigned char*)malloc(width*height*sizeof(unsigned char));


   int n = 0;
   while(!feof(inputImage))
	 {
         originalVec[n] = fgetc(inputImage);
         n++;
   }

   int j = 0;
   for(int i = 0; i < width*height*3; i+=3)
	 {
      original_B[j] = originalVec [i];
      original_G[j] = originalVec [i + 1];
      original_R[j] = originalVec [i + 2];
      j++;
   }
   for(int i = 0; i < width*height; i++)
	 {
      blurBlue[i] = filter_matrix(original_B, width, height, i, filterSize);
      blurRed[i] = filter_matrix(original_R, width, height, i, filterSize);
      blurGreen[i] = filter_matrix(original_G, width, height, i, filterSize);
   }

   j = 0;
   for(int i = 0; i < width*height*3; i += 3) //se crea nueva imagen
	 {
      blurVec[i] = blurBlue[j];
      blurVec[i + 1] = blurGreen[j];
      blurVec[i + 2] = blurRed[j];
      j++;
   }

   for(int i = 0; i < width*height*3; i++)
	 {
      fputc(blurVec [i], outputImage);
   }

   fclose(inputImage);
   fclose(outputImage);

   tm2=omp_get_wtime();
   time=tm2-tm1;
   printf("tomo (%lf) segundos\n", time);
}


int main()
{
   omp_set_num_threads(NUM_THREADS);
   #pragma omp parallel
   for (int i = 0; i < 3; i++)
	 {
      blurring(7, i+1);
     }
   return 0;
}
```
En mi equipo resultó ser un programa que requería bastante tiempo

![image](https://user-images.githubusercontent.com/93226207/203630272-c145dfea-ae61-4672-8b6d-af695490da2e.png)

![image](https://user-images.githubusercontent.com/93226207/203629280-723a8389-cb21-443b-bd73-939ec353f778.png)

Ahora, para la maquina virtual se importó una sola imagen igual por cuestiones de experimentación y espacio.

![image](https://user-images.githubusercontent.com/93226207/203202579-4b22352e-ed6c-4ac4-b4ee-d7a44d54fe45.png)

Cuando se ejecuta y copila se puede observar el tiempo que demoró y con "ls" se puede consultar el archivo.bmp creado en la carpeta.

![image](https://user-images.githubusercontent.com/93226207/203215194-2d002af0-0d7e-4d6d-bcee-a2ec2f8d70e4.png)

![image](https://user-images.githubusercontent.com/93226207/203215242-a3e1630b-35aa-4138-97c3-5b33df67fbb9.png)

Esta actividad fue la última en realizarse con paralelización, se aprecia que tarda 4 minutos en "blurear" la imagen, lo cual sigue siendo un mejor tiempo en la maquina virtual que en mi equipo. Para esta cuarta actividad lo único que puede considerarse como mejora, es que con un mayor periodo de tiempo para su desarrollo, lograr programar un código más eficiente. 

Todos los códigos se anexan en la sección <>Code con un ligero cambio en el nombre para una mejor identificación de cual es cual, también se incluyen las dos imágenes que se usaron de prueba en la máquina virtual para las dos últimas actividades. 

### Conclusión

Esta actividad integradora de los conocimientos adquiridos a lo largo del módulo, me permitió descubrir los beneficios que tiene utilizar un servicio de cómputo en la nube, además de probar las ventajas que tiene el sistema operativo Linux al ejecutar los programas. El integrar todas las actividades del módulo en este reporte, me hizo recordar las características y la importancia de la paralelización de tareas a nivel de C. 

Considero que se logró el objetivo de esta última actividad, el cual fue probar un servicio en la nube, comparar los resultados y verificar el funcionamiento que se propone al emplear esta herramienta online. Un servicio de computo en la nube siempre será más eficiente que un equipo personal, ya que no tiene tarjeta de audio, aplicaciones en segundo plano, tarjeta de red y muchos otros componentes que una laptop suele tener. Por lo tanto es mejor usar un servicio en la nube porque únicamente se va a enfocar en la tarea que se le otorgó a la máquina virtual, que en este caso fue ejecutar los programas.











