<template>
  <div class="hello">
    <link
    rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"
  />
    <h1>{{ msg }}</h1>
  
    <h3>EXAMEN PREVIO AL EXAMEN</h3>
    <h5 class="animate__animated animate__bounce">brenda lucero soto mendoza</h5>
    <form>
          <div class="mb-3">
          <div class="caja-texto">
   
          <input type="email" class="form-control" id="exampleInputEmail1" aria-describedby="emailHelp">
          </div>
          </div>
<button type="button" @click="mostrarMensaje =!mostrarMensaje" class="btn btn-outline-warning">VISUALIZAR</button> 
<p v-if="mostrarMensaje">ESTE ES UNA PRUEVA AL EXAMEN</p>    <!--muestra eszte parrafo solo si mostrar mensaje es true--> 
</form>
  </div>
            </template>

<script>
export default {
  name: 'HelloWorld',
  data(){
    return{
      mostrarMensaje:false,
 }
}
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
h3 {
  margin: 40px 0 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: hwb(64 2% 0%);
}
.caja-texto{
margin: auto;
border:3px solid;
  width: 30%;

}
</style>
git remote add origin https://github.com/luzma125/ejercicio2.git
