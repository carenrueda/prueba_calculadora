Calculadora Web con Vue 3
Este es un proyecto de calculadora web que desarrollé como parte de una prueba técnica. La idea era demostrar mis conocimientos en Vue 3 usando la Composition API.
¿Qué hace?
Es una calculadora básica que funciona en el navegador. Puede hacer las operaciones matemáticas típicas: sumar, restar, multiplicar y dividir. También tiene algunas funciones extras como cambiar el signo de los números y un botón para borrar por si te equivocas.
Cómo instalar y correr el proyecto
Primero necesitas tener instalado Node.js en tu computadora. Si ya lo tienes, estos son los pasos:
bash# Clonar el repositorio
git clone https://github.com/carenrueda/prueba_calculadora.git

# Entrar a la carpeta
cd prueba_calculadora

# Instalar lo que necesita
npm install

# Correr el proyecto
npm run dev
Después de hacer eso, abre tu navegador y ve a la dirección que te aparece en la terminal (normalmente es http://localhost:5173).
Estructura de archivos
El proyecto está organizado así:
src/
├── components/
│   ├── Calculator.vue           # Aquí está toda la lógica principal
│   ├── CalculatorDisplay.vue    # La pantalla donde se ven los números
│   └── CalculatorButton.vue     # Los botones (reutilizable)
├── App.vue                       # Componente principal
└── main.js
Funcionalidades
Lo básico:

Suma, resta, multiplicación y división
Números con decimales
Cambiar entre positivo y negativo con el botón +/-

Botones especiales:

AC: Borra todo y empieza de nuevo
←: Borra el último número que escribiste
+/-: Cambia el signo del número

Tecnologías que usé

Vue 3 con Composition API (es la forma más moderna de usar Vue)
Vite para que todo corra más rápido
Solo CSS, sin frameworks adicionales

Cosas que aprendí haciendo esto
Al principio tuve que pensar bien cómo manejar el estado de la calculadora (o sea, recordar qué número escribiste antes, qué operación seleccionaste, etc). Decidí usar variables reactivas con ref() para que todo se actualice automático en la pantalla.
También me di cuenta de que JavaScript a veces tiene problemas raros con los decimales (como que 0.1 + 0.2 no da exactamente 0.3), así que tuve que agregar un redondeo en los cálculos.
Lo más complicado fue hacer que las operaciones encadenadas funcionen bien (como cuando haces 5 + 3 + 2 sin presionar igual entre medio).
Comandos útiles
bash# Modo desarrollo
npm run dev

# Compilar para producción
npm run build

# Ver la versión compilada
npm run preview
Decisiones de diseño
Dividí la calculadora en 3 componentes para que sea más fácil de mantener:

Uno para la pantalla
Uno para los botones (que se reutiliza como 20 veces)
Uno principal que tiene toda la lógica

Los colores los elegí pensando en que se viera moderna pero no muy complicada. El diseño es responsive, así que funciona en celulares también.
Notas
Si encuentras algún bug o algo que se pueda mejorar, cualquier feedback es bienvenido.