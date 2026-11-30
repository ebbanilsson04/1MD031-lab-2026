<template>
  <div>
    <h3>{{burger.name  }}</h3>
    <img v-bind:src="burger.img" style="width:10rem;">
    <ul>
      <li>{{ burger.kCal }}</li>
      <li>Serveras med pommes</li>
      <li v-if="burger.lactose">
        <span class="obsIngredients">Innehåller laktos  </span>
      </li>
      <li v-if="burger.gluten">
        <span class="obsIngredients">Innehåller gluten  </span>
      </li>
    </ul>
    <p>{{ amountOrdered }} </p>
    <button v-on:click="removeBurger">-</button>
    <button v-on:click="addBurger">+</button>
  </div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },

  data: function() {
    return{
      amountOrdered:0
    }
  },
  methods: {
    addBurger: function() {
      this.amountOrdered +=1;
      this.$emit('orderedBurger', {name: this.burger.name, 
                                  amount: this.amountOrdered
                                  }
      );
    },
    removeBurger: function() {
      this.amountOrdered-=1;
      this.$emit('orderedBurger', {name: this.burger.name, 
                                  amount: this.amountOrdered
                                  }
      );
    }
  }

 
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.obsIngredients {
    color: #741499
}
.obsIngredients {
    font-weight: bold;
}


</style>