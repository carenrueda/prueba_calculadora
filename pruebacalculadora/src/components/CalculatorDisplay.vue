<template>
    <div class="pantalla">
        <div class="operacion-anterior">{{ operacionAnterior }}</div>
        <div class="valor-actual">{{ valorMostrado }}</div>
    </div>
</template>

<script setup>
defineProps({
    valorMostrado: {
        type: String,
        default: '0'
    },
    operacionAnterior: {
        type: String,
        default: ''
    }
})
</script>

<style scoped>
.pantalla {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 20px;
    border-radius: 15px 15px 0 0;
    text-align: right;
    min-height: 100px;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    box-shadow: inset 0 -2px 10px rgba(0, 0, 0, 0.1);
}

.operacion-anterior {
    font-size: 16px;
    color: rgba(255, 255, 255, 0.6);
    min-height: 20px;
    margin-bottom: 5px;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.valor-actual {
    font-size: 36px;
    font-weight: 600;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    letter-spacing: 1px;
}
</style>