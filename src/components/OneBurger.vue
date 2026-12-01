<template>
<div>
  <h3>
      {{burger.name}}
  </h3>
    <img v-bind:src="burger.img" style="width: 350px">
  <p>
  Innehåller följande allergener
  </p>
  <ul>
    <li v-if="burger.gluten">Gluten</li>
      <li v-if="burger.egg">Ägg</li>
      <li v-if="burger.lactose">Laktos</li>
      <li v-if="!burger.vegetarian">Ej vegetarisk</li>
  </ul>
  <button type="changeamount" v-on:click="decreaseAmount">
          -
        </button>
        {{amountOrdered}}
  <button type="changeamount" v-on:click="increaseAmount">
          +
        </button>
</div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function() {
    return {
      amountOrdered:0,
      }
  },
  methods:{
    decreaseAmount: function(){
      if (this.amountOrdered > 0){
        this.amountOrdered=this.amountOrdered-1
        this.$emit('orderedBurger', { name:   this.burger.name, 
                                amount: this.amountOrdered 
                              });
      }
    },
    increaseAmount: function(){
      this.amountOrdered=this.amountOrdered+1
      this.$emit('orderedBurger', { name:   this.burger.name, 
                                amount: this.amountOrdered 
                              });
      },
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>

div {
  margin: 0em 2em;
}

.allergenes {
    font-weight: bold;
}

</style>