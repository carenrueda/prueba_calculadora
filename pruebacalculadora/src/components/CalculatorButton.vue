<template>
    <button :class="['boton-calc', tipoBoton]" @click="manejarClick">
        {{ valor }}
    </button>
</template>

<script setup>
const props = defineProps({
    valor: {
        type: String,
        required: true
    },
    tipoBoton: {
        type: String,
        default: 'numero'
    }
})

const emit = defineEmits(['click-boton'])

const manejarClick = () => {
    emit('click-boton', props.valor)
}
</script>

<style scoped>
.boton-calc {
    font-size: 20px;
    padding: 20px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    transition: all 0.2s ease;
    font-weight: 500;
    box-shadow: 0 3px 8px rgba(0, 0, 0, 0.1);
}

.boton-calc:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 12px rgba(0, 0, 0, 0.15);
}

.boton-calc:active {
    transform: translateY(0);
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.numero {
    background-color: #f5f5f5;
    color: #333;
}

.numero:hover {
    background-color: #e8e8e8;
}

.operador {
    background-color: #ff9500;
    color: white;
}

.operador:hover {
    background-color: #e68600;
}

.funcion {
    background-color: #d4d4d2;
    color: #333;
}

.funcion:hover {
    background-color: #c4c4c2;
}

.igual {
    background-color: #34c759;
    color: white;
}

.igual:hover {
    background-color: #2db04a;
}
</style>