[[MIT OpenCourseWare]]
[[GOALS]]
Estas metas buscan demostrar que  estas haciendo lo correcto, lo mejor y poder comunicar estas ideaqs a otra gente y no solo alas computadorass

[[Algoritmo]]
Que es un algoritmo
Un problema con entradas y salidas
en la que una entrada puede apuntar a distintas salidas

caso del cumpleanos

For birthday Problem: 
	Tener un registro
	Entrevistar a los estudiantes en algun orden
		(Que es entrevistar) checar si el cumpleanos ya esta registrado
		Si si regresar el match del registro
	agregar un nuevo estudiante al registro
	Si no hay ningun match en el registro RETURN NONE

Como checar si es correcto
Usar [[INDUCCION]]

Correctness
	INDUCTIVE HYPOOTESIS: SI los primeros de K en los estudiantes contienen una coincidencia antes de que los entrevistes regresar students K + 1
- [x] BASE CASE: K = 0 
Asumimos la Hipotesis Inductiva Para K = K'
	Si k' contiene una coincidencia => ya devuelta por la induccion
	De lo contrario Si k' + 1 no contiene una coincidencia se comparara con todos los alumnos por fuerza bruta

[[EFICIENCIA]]