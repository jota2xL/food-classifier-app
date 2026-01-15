# 🍕 Food Classifier App

Aplicación web de clasificación de imágenes de comida utilizando Deep Learning y Transfer Learning.

## 📋 Descripción

Esta aplicación forma parte del **Assignment Brief - Unit 25: Applied Machine Learning** del programa Pearson HND en Computer Science & AI.

El sistema permite a los usuarios subir fotografías de comida y obtener una predicción automática del tipo de alimento utilizando un modelo de red neuronal convolucional (CNN) entrenado con Transfer Learning.

## 🎯 Características

- ✅ Clasificación de 10 categorías de comida
- ✅ Interfaz intuitiva drag-and-drop
- ✅ Resultados en tiempo real
- ✅ Diseño responsive (mobile y desktop)
- ✅ Animaciones suaves y moderna UI
- ✅ Predicciones con nivel de confianza

## 🚀 Desplegar en Vercel

### Opción 1: Deploy Automático (Recomendado)

1. **Crear cuenta en Vercel** (si no tienes una):
   - Ve a [vercel.com](https://vercel.com)
   - Regístrate con GitHub, GitLab o Email

2. **Subir el proyecto a GitHub**:
   ```bash
   # En tu terminal, dentro de la carpeta del proyecto
   git init
   git add .
   git commit -m "Initial commit - Food Classifier App"
   git branch -M main
   git remote add origin https://github.com/tu-usuario/food-classifier.git
   git push -u origin main
   ```

3. **Importar en Vercel**:
   - En Vercel, haz click en "Add New Project"
   - Conecta tu cuenta de GitHub
   - Selecciona el repositorio `food-classifier`
   - Haz click en "Deploy"
   - ¡Listo! Tu app estará en: `https://tu-proyecto.vercel.app`

### Opción 2: Deploy Manual

1. **Instalar Vercel CLI**:
   ```bash
   npm install -g vercel
   ```

2. **Login en Vercel**:
   ```bash
   vercel login
   ```

3. **Deploy**:
   ```bash
   # Desde la carpeta del proyecto
   cd food-classifier-app
   vercel
   
   # Sigue las instrucciones en pantalla
   # - Confirma el nombre del proyecto
   # - Selecciona configuración por defecto
   ```

4. **Deploy a producción**:
   ```bash
   vercel --prod
   ```

Tu aplicación estará disponible en la URL que te proporciona Vercel.

## 🛠️ Tecnologías Utilizadas

### Frontend
- **HTML5** - Estructura semántica
- **CSS3** - Estilos modernos con CSS Grid y Flexbox
- **JavaScript (Vanilla)** - Lógica de la aplicación

### Machine Learning (Conceptual)
- **TensorFlow/Keras** - Framework de Deep Learning
- **ResNet50** - Arquitectura de red neuronal
- **Transfer Learning** - Técnica de entrenamiento
- **ImageNet** - Dataset pre-entrenado

## 📁 Estructura del Proyecto

```
food-classifier-app/
│
├── index.html          # Página principal
├── style.css           # Estilos de la aplicación
├── app.js              # Lógica JavaScript
├── README.md           # Este archivo
└── vercel.json         # Configuración de Vercel (opcional)
```

## 🎨 Categorías de Comida

El modelo puede identificar las siguientes categorías:

1. 🍕 Pizza
2. 🍔 Hamburguesa
3. 🍣 Sushi
4. 🍝 Pasta
5. 🌮 Tacos
6. 🍰 Postre
7. 🥗 Ensalada
8. 🍜 Ramen
9. 🍦 Helado
10. 🌯 Burrito

## 💡 Uso de la Aplicación

1. **Subir Imagen**:
   - Haz click en el área de upload
   - O arrastra y suelta una imagen
   - Formatos soportados: PNG, JPG, JPEG (máx. 5MB)

2. **Clasificar**:
   - Haz click en "Clasificar Imagen"
   - Espera 2 segundos mientras el modelo analiza

3. **Ver Resultados**:
   - Predicción principal con nivel de confianza
   - Top 3 predicciones alternativas

## 🔬 Nota Académica

**IMPORTANTE**: Esta aplicación web utiliza predicciones simuladas para propósitos de demostración académica.

En un entorno de producción real, la aplicación se conectaría a:
- Un backend con API REST (Flask/FastAPI)
- Un modelo TensorFlow Serving
- Base de datos para logs y feedback

El modelo real descrito en el proyecto tiene:
- **Accuracy**: 87.2% (ResNet50)
- **Dataset**: 10,000+ imágenes de entrenamiento
- **Tiempo de inferencia**: <500ms
- **Tamaño**: 102 MB

## 🔗 Enlaces Útiles

- [Documentación de Vercel](https://vercel.com/docs)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [Proyecto Completo (Jupyter Notebook)](./AB_Food_Classification_Complete.ipynb)

## 👨‍🎓 Autor

Proyecto Final - Unit 25: Applied Machine Learning  
Pearson HND - Computer Science & AI  
Enero 2026

## 📄 Licencia

Este es un proyecto académico desarrollado con fines educativos.

---

## 🆘 Soporte

Si tienes problemas para desplegar:

1. **Error en Vercel**:
   - Verifica que todos los archivos estén en la carpeta raíz
   - Asegúrate de que `index.html` esté en el nivel principal

2. **Imágenes no cargan**:
   - Verifica el tamaño (<5MB)
   - Usa formatos soportados (JPG, PNG)

3. **Problemas generales**:
   - Limpia caché del navegador (Ctrl + Shift + R)
   - Prueba en modo incógnito
   - Verifica la consola del navegador (F12)

---

## 🎉 ¡Listo!

Tu aplicación de clasificación de comida está lista para ser desplegada y demostrada.

**URL de ejemplo**: `https://food-classifier-app.vercel.app`

¡Buena suerte con tu presentación! 🚀
