<template>
  <div class="relative flex h-full min-h-screen w-full flex-col bg-gradient-shapes overflow-x-hidden font-display sm:max-w-md sm:mx-auto sm:border-x sm:border-slate-800 shadow-2xl">
    
    <!-- App Bar -->
    <div class="flex items-center p-4 pb-2 justify-between z-10 sticky top-0 glass-panel border-x-0 border-t-0 border-b">
      <button aria-label="Menu" class="flex size-12 shrink-0 items-center justify-center rounded-full glass-button hover:bg-white/10">
        <span class="material-symbols-outlined text-white">menu</span>
      </button>
      <h2 class="text-white text-lg font-bold leading-tight tracking-tight flex-1 text-center">GlassCalc Vue</h2>
      <button aria-label="Settings" class="flex size-12 shrink-0 items-center justify-center rounded-full glass-button hover:bg-white/10">
        <span class="material-symbols-outlined text-white">settings</span>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto pb-6 px-4 space-y-6 pt-4 z-10">
      
      <!-- Mini List Widget (Mostrando o estado atual reativo) -->
      <div class="flex flex-wrap gap-3">
        <div class="glass-panel flex min-w-[90px] flex-1 basis-[fit-content] flex-col gap-2 rounded-xl p-3 items-center text-center">
          <p class="text-white tracking-tight text-xl font-bold leading-tight">{{ num1 }}</p>
          <div class="flex items-center gap-2"><p class="text-slate-300 text-xs font-medium uppercase tracking-wider">A</p></div>
        </div>
        <div class="glass-panel flex min-w-[70px] flex-1 basis-[fit-content] flex-col gap-2 rounded-xl p-3 items-center text-center">
          <p class="text-primary tracking-tight text-2xl font-bold leading-tight">{{ operation }}</p>
          <div class="flex items-center gap-2"><p class="text-slate-300 text-xs font-medium uppercase tracking-wider">Op</p></div>
        </div>
        <div class="glass-panel flex min-w-[90px] flex-1 basis-[fit-content] flex-col gap-2 rounded-xl p-3 items-center text-center">
          <p class="text-white tracking-tight text-xl font-bold leading-tight">{{ num2 }}</p>
          <div class="flex items-center gap-2"><p class="text-slate-300 text-xs font-medium uppercase tracking-wider">B</p></div>
        </div>
      </div>

      <!-- Main Calculator Interface (Adaptada para Inputs em vez de Keypad) -->
      <div class="glass-panel rounded-3xl p-5 flex flex-col gap-5 mt-4">
        
        <!-- Display de Resultado -->
        <div class="flex flex-col items-end gap-1 px-2 py-2 mb-2 border-b border-white/10 pb-4">
          <p class="text-slate-400 text-lg font-medium tracking-wide">{{ num1 || 0 }} {{ operation }} {{ num2 || 0 }}</p>
          <p class="text-white text-5xl font-light tracking-tight overflow-x-auto w-full text-right pb-1 scrollbar-hide">{{ formattedResult }}</p>
        </div>

        <!-- Formulários de Entrada Glassmorphism -->
        <div class="flex flex-col gap-4">
          <!-- Input 1 -->
          <div>
            <label class="block text-xs font-medium text-slate-400 uppercase tracking-wider mb-2 pl-1">Primeiro Número</label>
            <input 
              type="number" 
              v-model.number="num1"
              class="w-full bg-white/5 border border-white/10 rounded-2xl px-4 py-4 text-xl text-white focus:border-primary focus:ring-1 focus:ring-primary focus:bg-white/10 outline-none transition-all placeholder:text-slate-600 glass-button"
              placeholder="Digite o número 1"
            />
          </div>

          <!-- Select Operator -->
          <div>
            <label class="block text-xs font-medium text-slate-400 uppercase tracking-wider mb-2 pl-1">Operação</label>
            <div class="relative">
              <select 
                v-model="operation"
                class="w-full bg-white/5 border border-white/10 rounded-2xl px-4 py-4 text-xl text-white appearance-none focus:border-primary focus:ring-1 focus:ring-primary focus:bg-white/10 outline-none transition-all glass-button cursor-pointer"
              >
                <option value="+" class="bg-slate-800 text-white">Soma (+)</option>
                <option value="-" class="bg-slate-800 text-white">Subtração (-)</option>
                <option value="*" class="bg-slate-800 text-white">Multiplicação (×)</option>
                <option value="/" class="bg-slate-800 text-white">Divisão (÷)</option>
              </select>
              <!-- Icone customizado para o select -->
              <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-4 text-slate-400">
                <span class="material-symbols-outlined">expand_more</span>
              </div>
            </div>
          </div>

          <!-- Input 2 -->
          <div>
            <label class="block text-xs font-medium text-slate-400 uppercase tracking-wider mb-2 pl-1">Segundo Número</label>
            <input 
              type="number" 
              v-model.number="num2"
              class="w-full bg-white/5 border border-white/10 rounded-2xl px-4 py-4 text-xl text-white focus:border-primary focus:ring-1 focus:ring-primary focus:bg-white/10 outline-none transition-all placeholder:text-slate-600 glass-button"
              placeholder="Digite o número 2"
            />
          </div>
        </div>

      </div>

      <!-- Historico Decorativo -->
      <div class="glass-panel rounded-2xl overflow-hidden mt-2">
        <div class="px-4 py-3 border-b border-white/10 flex justify-between items-center bg-white/5">
          <h3 class="text-sm font-semibold text-white">Cálculo Atual</h3>
        </div>
        <div class="flex flex-col">
          <div class="flex items-center gap-4 px-4 min-h-[64px] py-2 justify-between hover:bg-white/5 transition-colors cursor-pointer">
            <div class="flex items-center gap-4">
              <div class="flex items-center justify-center rounded-full bg-primary/20 text-primary shrink-0 size-10">
                <span class="material-symbols-outlined text-[20px]">calculate</span>
              </div>
              <div class="flex flex-col justify-center">
                <p class="text-white text-sm font-medium leading-normal line-clamp-1">Resultado em Tempo Real</p>
                <p class="text-slate-400 text-xs font-normal leading-normal line-clamp-1">{{ num1 || 0 }} {{ operation }} {{ num2 || 0 }} = {{ formattedResult }}</p>
              </div>
            </div>
            <button aria-label="Use value" class="text-slate-400 hover:text-white">
              <span class="material-symbols-outlined text-[20px]">south_east</span>
            </button>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const num1 = ref(142);
const num2 = ref(3.14);
const operation = ref('+');

const result = computed(() => {
    // Tratando valores caso o input fiqye vazio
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
