GRAFICACION  

CREACION DE UN POLIGONO

como primer paso tendremos que descargar blender saber como usarla ya que sabemos usarlo podemos seguir con el codigo del poligono
<img width="1359" height="698" alt="image" src="https://github.com/user-attachments/assets/1d33a991-ab33-42db-a0e3-f3e9bb7ef80f" />


Limpiar la escena 

bpy.ops.object.select_all(action='SELECT') 

bpy.ops.object.delete() 

Crear la malla y el objeto 

malla = bpy.data.meshes.new(nombre) 

objeto = bpy.data.objects.new(nombre, malla) 

bpy.context.collection.objects.link(objeto) 

Calcular los vértices (matemática clave) 

angulo = 2 * math.pi * i / lados  

x = radio * math.cos(angulo)  

y = radio * math.sin(angulo) 

Crear las aristas 

aristas.append((i, (i + 1) % lados)) 

Crear la cara del polígono 

caras = [list(range(lados))] 

Cargar los datos en la malla 

malla.from_pydata(vertices, aristas, caras) 

malla.update() 

Ejecutar la práctica 

crear_poligono_2d("Poligono2D", lados=6, radio=5) 

En esta práctica: 

Se utilizó Python y bpy para crear geometría desde código 

Se aplicaron conceptos matemáticos (trigonometría) 

como resultado se hace el poligono

Se construyó una malla manualmente con vértices, aristas y caras 

Se comprendió cómo Blender maneja objetos desde scripting 
<img width="623" height="389" alt="image" src="https://github.com/user-attachments/assets/d23d812f-3fe5-4455-bd5f-99b83b2034fc" />

el codigo que utilizamos es este 

<img width="684" height="612" alt="image" src="https://github.com/user-attachments/assets/925c408c-b40a-4318-b268-1b521ea4017f" />
