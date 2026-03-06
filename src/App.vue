<script setup>
import { ref, computed } from 'vue';

const num1 = ref(0);
const num2 = ref(0);
const operation = ref('+');

const result = computed(() => {
    const n1 = parseFloat(num1.value) || 0;
    const n2 = parseFloat(num2.value) || 0;

    switch (operation.value) {
        case '+':
            return n1 + n2;
        case '-':
            return n1 - n2;
        case '*':
            return n1 * n2;
        case '/':
            return n2 !== 0 ? n1 / n2 : 'Erro: Divisão por zero';
        default:
            return 0;
    }
});

const formattedResult = computed(() => {
    if (typeof result.value === 'string') return result.value;
    
    return Number.isInteger(result.value) 
        ? result.value 
        : parseFloat(result.value.toFixed(8));
});
</script>

<template>
  <div class="app-container">
    <h1 class="title">Calculadora Vue</h1>

    <div class="input-group">
        <label for="num1">Primeiro Número</label>
        <input 
            type="number" 
            id="num1" 
            v-model.number="num1" 
            class="input-field" 
            placeholder="0"
        >
    </div>

    <div class="input-group">
        <label for="operation">Operação</label>
        <select 
            id="operation" 
            v-model="operation" 
            class="select-field"
        >
            <option value="+">Soma (+)</option>
            <option value="-">Subtração (-)</option>
            <option value="*">Multiplicação (×)</option>
            <option value="/">Divisão (÷)</option>
        </select>
    </div>

    <div class="input-group">
        <label for="num2">Segundo Número</label>
        <input 
            type="number" 
            id="num2" 
            v-model.number="num2" 
            class="input-field" 
            placeholder="0"
        >
    </div>

    <div class="result-container">
        <div class="result-label">Resultado</div>
        <p class="result-value">{{ formattedResult }}</p>
    </div>
  </div>
</template>

<style scoped>
.app-container {
    background-color: #ffffff;
    padding: 2.5rem;
    border-radius: 20px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
    width: 100%;
    max-width: 400px;
    transition: transform 0.3s ease;
}

.title {
    text-align: center;
    font-size: 1.8rem;
    font-weight: 700;
    color: #2c3e50;
    margin-bottom: 2rem;
    margin-top: 0;
}

.input-group {
    margin-bottom: 1.5rem;
}

.input-group label {
    display: block;
    font-size: 0.9rem;
    font-weight: 600;
    color: #64748b;
    margin-bottom: 0.5rem;
}

.input-field, .select-field {
    width: 100%;
    padding: 0.875rem 1rem;
    font-size: 1.1rem;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    background-color: #f8fafc;
    color: #1e293b;
    outline: none;
    transition: all 0.2s ease;
    box-sizing: border-box;
    font-family: 'Inter', sans-serif;
}

.input-field:focus, .select-field:focus {
    border-color: #3b82f6;
    background-color: #ffffff;
    box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.1);
}

.select-field {
    cursor: pointer;
    appearance: none;
    background-image: url('data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22292.4%22%20height%3D%22292.4%22%3E%3Cpath%20fill%3D%22%2364748b%22%20d%3D%22M287%2069.4a17.6%2017.6%200%200%200-13-5.4H18.4c-5%200-9.3%201.8-12.9%205.4A17.6%2017.6%200%200%200%200%2082.2c0%205%201.8%209.3%205.4%2012.9l128%20127.9c3.6%203.6%207.8%205.4%2012.8%205.4s9.2-1.8%2012.8-5.4L287%2095c3.5-3.5%205.4-7.8%205.4-12.8%200-5-1.9-9.2-5.5-12.8z%22%2F%3E%3C%2Fsvg%3E');
    background-repeat: no-repeat;
    background-position: right 1rem top 50%;
    background-size: 0.65rem auto;
    padding-right: 2.5rem;
}

.result-container {
    margin-top: 2rem;
    padding: 1.5rem;
    background: linear-gradient(135deg, #eff6ff 0%, #dbeafe 100%);
    border-radius: 12px;
    text-align: center;
    border: 1px solid #bfdbfe;
}

.result-label {
    font-size: 0.85rem;
    font-weight: 700;
    color: #3b82f6;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: 0.5rem;
}

.result-value {
    font-size: 2.5rem;
    font-weight: 700;
    color: #1e3a8a;
    margin: 0;
    word-break: break-all;
}
</style>
