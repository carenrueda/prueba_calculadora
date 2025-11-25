<template>
    <div class="calculadora">
        <CalculatorDisplay :valor-mostrado="pantallaActual" :operacion-anterior="pantallaAnterior" />

        <div class="grilla-botones">

            <CalculatorButton valor="AC" tipo-boton="funcion" @click-boton="limpiarTodo" />
            <CalculatorButton valor="←" tipo-boton="funcion" @click-boton="borrarUltimo" />
            <CalculatorButton valor="+/-" tipo-boton="funcion" @click-boton="cambiarSigno" />
            <CalculatorButton valor="÷" tipo-boton="operador" @click-boton="establecerOperacion" />


            <CalculatorButton valor="7" tipo-boton="numero" @click-boton="agregarNumero" />
            <CalculatorButton valor="8" tipo-boton="numero" @click-boton="agregarNumero" />
            <CalculatorButton valor="9" tipo-boton="numero" @click-boton="agregarNumero" />
            <CalculatorButton valor="×" tipo-boton="operador" @click-boton="establecerOperacion" />


            <CalculatorButton valor="4" tipo-boton="numero" @click-boton="agregarNumero" />
            <CalculatorButton valor="5" tipo-boton="numero" @click-boton="agregarNumero" />
            <CalculatorButton valor="6" tipo-boton="numero" @click-boton="agregarNumero" />
            <CalculatorButton valor="-" tipo-boton="operador" @click-boton="establecerOperacion" />


            <CalculatorButton valor="1" tipo-boton="numero" @click-boton="agregarNumero" />
            <CalculatorButton valor="2" tipo-boton="numero" @click-boton="agregarNumero" />
            <CalculatorButton valor="3" tipo-boton="numero" @click-boton="agregarNumero" />
            <CalculatorButton valor="+" tipo-boton="operador" @click-boton="establecerOperacion" />


            <CalculatorButton valor="0" tipo-boton="numero" class="boton-cero" @click-boton="agregarNumero" />
            <CalculatorButton valor="." tipo-boton="numero" @click-boton="agregarDecimal" />
            <CalculatorButton valor="=" tipo-boton="igual" @click-boton="calcular" />
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'
import CalculatorDisplay from './CalculatorDisplay.vue'
import CalculatorButton from './CalculatorButton.vue'


const pantallaActual = ref('0')
const pantallaAnterior = ref('')
const operacionActual = ref(null)
const valorPrevio = ref(null)
const debeReiniciarPantalla = ref(false)


const agregarNumero = (numero) => {
    if (debeReiniciarPantalla.value) {
        pantallaActual.value = numero
        debeReiniciarPantalla.value = false
        return
    }

    if (pantallaActual.value == '0') {
        pantallaActual.value = numero
    } else {
        pantallaActual.value += numero
    }
}


const agregarDecimal = () => {
    if (debeReiniciarPantalla.value) {
        pantallaActual.value = '0.'
        debeReiniciarPantalla.value = false
        return
    }

    if (!pantallaActual.value.includes('.')) {
        pantallaActual.value += '.'
    }
}


const establecerOperacion = (operacion) => {
    if (operacionActual.value !== null && !debeReiniciarPantalla.value) {
        calcular()
    }

    valorPrevio.value = parseFloat(pantallaActual.value)
    operacionActual.value = operacion
    pantallaAnterior.value = `${pantallaActual.value} ${operacion}`
    debeReiniciarPantalla.value = true
}


const calcular = () => {
    if (operacionActual.value == null || valorPrevio.value === null) {
        return
    }

    const numeroActual = parseFloat(pantallaActual.value)
    const numeroPrevio = valorPrevio.value
    let resultado = 0

    switch (operacionActual.value) {
        case '+':
            resultado = numeroPrevio + numeroActual
            break
        case '-':
            resultado = numeroPrevio - numeroActual
            break
        case '×':
            resultado = numeroPrevio * numeroActual
            break
        case '÷':
            if (numeroActual == 0) {
                pantallaActual.value = 'Error'
                pantallaAnterior.value = ''
                operacionActual.value = null
                valorPrevio.value = null
                debeReiniciarPantalla.value = true
                return
            }
            resultado = numeroPrevio / numeroActual
            break
    }


    resultado = Math.round(resultado * 100000000) / 100000000

    pantallaActual.value = resultado.toString()
    pantallaAnterior.value = ''
    operacionActual.value = null
    valorPrevio.value = null
    debeReiniciarPantalla.value = true
}


const limpiarTodo = () => {
    pantallaActual.value = '0'
    pantallaAnterior.value = ''
    operacionActual.value = null
    valorPrevio.value = null
    debeReiniciarPantalla.value = false
}


const borrarUltimo = () => {
    if (pantallaActual.value == 'Error') {
        limpiarTodo()
        return
    }

    if (pantallaActual.value.length > 1) {
        pantallaActual.value = pantallaActual.value.slice(0, -1)
    } else {
        pantallaActual.value = '0'
    }
}


const cambiarSigno = () => {
    if (pantallaActual.value == '0' || pantallaActual.value == 'Error') {
        return
    }

    if (pantallaActual.value.startsWith('-')) {
        pantallaActual.value = pantallaActual.value.substring(1)
    } else {
        pantallaActual.value = '-' + pantallaActual.value
    }
}
</script>

<style scoped>
.calculadora {
    max-width: 350px;
    margin: 0 auto;
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
    overflow: hidden;
}

.grilla-botones {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
    padding: 15px;
    background-color: #f8f8f8;
}

.boton-cero {
    grid-column: span 2;
}
</style>