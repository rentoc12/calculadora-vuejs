<template>
  <div class="container">
    <h1>Calculadora Aritmética</h1>
    
    <input type="number" v-model.number="numero1" placeholder="Digite o primeiro número" />
    <input type="number" v-model.number="numero2" placeholder="Digite o segundo número" />

    <select v-model="operacao">
      <option value="soma">+</option>
      <option value="subtracao">-</option>
      <option value="multiplicacao">*</option>
      <option value="divisao">/</option>
    </select>

    <h2>Resultado: {{ resultado }}</h2>
  </div>
</template>

<script>
export default {
  data() {
    return {
      numero1: 0,
      numero2: 0,
      operacao: "soma"
    }
  },
  computed: {
    resultado() {
      switch (this.operacao) {
        case "soma":
          return this.numero1 + this.numero2
        case "subtracao":
          return this.numero1 - this.numero2
        case "multiplicacao":
          return this.numero1 * this.numero2
        case "divisao":
          return this.numero2 !== 0 ? (this.numero1 / this.numero2) : "Erro: Divisão por 0"
        default:
          return 0
      }
    }
  }
}
</script>

<style>

* {
  padding: 0;
  margin: 0;
  box-sizing: border-box;
  font-family: sans-serif;
}

body {
  background-image: linear-gradient(90deg, red, blue);
}
h2, h1 {
    color: #fff;
  }
.container {
  display: grid;
  max-width: 400px;
  margin: 50px auto;
  text-align: center;
  font-family: Arial, sans-serif;
  align-items: center;
  justify-content: center;
}

input, select {
  display: grid;
  margin: 10px auto;
  padding: 8px;
  width: 80%;
  border-radius: 10px;
  border: none;
  padding: 9px;
  background-color: #ccc;
}
</style>
