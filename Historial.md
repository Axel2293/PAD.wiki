## Problematicas
* **Los datos NaN en la columna _bmi_.:**
Para los datos NaN en BMI tenemos 2 opciones
1. Eliminar las filas con NaN: 
implicaría la perdida de 40 filas que si tuvieron un stroke, lo cual es el 16% de las observaciones que si tuvieron un stroke. Eliminarlas implica reducir aún más nuestros samples, que de por si ya son pocos ya que solo el 5 % de las observaciones (5110) registraron tener un stroke. Eliminar filas podría implicar que, si se da el caso, borremos categorías que solo se encuentran en esas filas, por ejemplo, podría ser que todos los datos con NaN son de tipo de trabajo rural y solo se encuentra esta categoría en estos datos, así que tendríamos que verificar que no exista alguna categoría que se extinguiría a la hora de borrar.

2. **Eliminar la columna BMI: **
si no encontramos una fuerte relación del bmi con la aparición de un stroke podríamos eliminar directamente la columna ya que no nos sirve para responder las preguntas de investigación.

* **Desbalance en la variable stroke:**
Tenemos un des balance problemático en la variable ya que contamos con 95% de personas que no tuvieron stroke y el resto si tuvieron, lo cual no es bueno a la hora de hacer predicciones (depende del modelo), debemos de utilizar métodos de sampleo:
https://machinelearningmastery.com/random-oversampling-and-undersampling-for-imbalanced-classification/

* **Datos unknown en la variable smoking_status:**
Contamos con alrededor de un 30% de datos donde no sabemos si fuman o no, smoking está en nuestras preguntas de investigación, así que es importante tener la Mayr cantidad de información para ver si se puede relacionar con stroke.
