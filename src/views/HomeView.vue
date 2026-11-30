<template>
  <header>
            <img src="/img/PURPLE.jpg">
            <h1>Välkommen till Ebba's Hamburgeria</h1>
           
        </header>
        <main>
            <section id="hamburgare">
                <h2>Välj hamburgare</h2>
                <p>Här väljer du en av våra goda hamburgare</p>
                <div class="wrapper">
                  <Burger v-for="burger in burgers" 
                          v-bind:burger="burger"
                          v-bind:key="burger.name"
                          v-on:orderedBurger="addToOrder($event)"/>
                </div>

            </section>

            <section id="information">
                <h2>Kundinformation</h2>
                <p>Fyll i dina uppgifter nedan</p>
                <form>
                   
                        <legend>Leveransinformation</legend>
                        <p>
                            <label for="För- och efternamn">Fullständigt namn:</label><br>
                            <input type="text" id="För- och efternamn" v-model="FullständigtNamn" required="required" placeholder="För- och efternamn">
                        </p>
                        <p><label for="Email">Email:</label><br>
                        <input type="email" id="Email" v-model="Email" required="required" placeholder="Email">
                    </p>

                    <p> 
                        <label for="Betalningsalternativ">Betalningsalternativ:</label><br>
                        <select id="Betalningsalternativ" v-model="Betalningsalternativ">
                            <option value="Kort">Kort</option>
                            <option selected="selected" value="Swish">Swish</option>
                            <option value="Kontant">Kontant</option>
                            <option value="Apple Pay">Apple Pay</option>
                        </select>

                    </p>

                    <p>
                    <label for="Kön">Kön:</label><br>
                    <input type="radio" id="Kvinna" v-model="Kön" value="Kvinna">
                    <label for="Kvinna">Kvinna</label><br>
                    <input type="radio" id="Man" v-model="Kön" value="Man">
                    <label for="Man">Man</label><br>
                    <input type="radio" id="Icke binär" v-model="Kön" value="Icke binär">
                    <label for="Icke binär">Icke binär</label><br>
                    <input type="radio" id="Vill ej uppge" v-model="Kön" value="Vill ej uppge" checked="checked">
                    <label for="Vill ej uppge">Vill ej uppge</label><br>
                    </p>

                </form>

                <button type="button" v-on:click="submitOrder">
                        <img src="/img/matleverans.png" style="width:30px;">
                        Beställ
                    </button>
                    
            </section>
        </main>
        <hr>
        <footer>
            <p>&copy; 2026 Ebba's Hamburgeria </p>
        </footer>
<div id="mapWrapper">
    <div id="map" v-on:click="setLocation">
        <div v-bind:style="{ left: location.x + 'px', 
                            top: location.y + 'px'}">
            T
        </div>
    </div>
</div>
</template>

<script>
import menu from '../assets/menu.json'
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'


const socket = io("localhost:3000");

function MenuItem(name, url, kCal, gluten, lactose) {
  this.name=name;
  this.url=url;
  this.kCal=kCal;
  this.gluten=gluten;
  this.lactose=lactose;
}

export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers:menu,
      FullständigtNamn:'',
      Email:'',
      Betalningsalternativ:"Swish",
      Kön: "Vill ej uppge",
      orderedBurgers:{},
      location: { x: 0,
                y: 0
                }
    }
  },

  methods: {
    addToOrder: function (event) {
        this.orderedBurgers[event.name]=event.amount;
    },
    submitOrder: function() {
        console.log("Fullständigt namn:", this.FullständigtNamn);
        console.log("Email:", this.Email);
        console.log("Betalingsalternativ:", this.Betalningsalternativ);
        console.log("Kön:", this.Kön);
        console.log("Beställda hamburgare:", this.orderedBurgers);

        socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: this.location.x,
                                        y: this.location.y,
                                        name: this.FullständigtNamn,
                                        email: this.Email,
                                        gender: this.Kön,
                                        payment: this.Betalningsalternativ
                                },
                                orderItems: this.orderedBurgers
                              });

    },
    
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addOrder: function (event) {
        var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
        this.location.x=event.clientX-10-offset.x;
        this.location.y=event.clientY-10-offset.y;
        
        socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: event.clientX - 10 - offset.x,
                                           y: event.clientY - 10 - offset.y },
                                orderItems: ["Beans", "Curry"]
                              }
                 );
                            },
    setLocation: function(event) {
        var offset = {x: event.currentTarget.getBoundingClientRect().left,
                      y: event.currentTarget.getBoundingClientRect().top};
        this.location.x=event.clientX - 10 - offset.x;
        this.location.y=event.clientY - 10 - offset.y;
    }
}
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Times+New+Roman&family=Cormorant:wght@700&display=swap');
body {
    font-size: 15pt;
    font-family: 'Times New Roman', serif;
}

p {
    color: rgb(198, 13, 155);
}

h1 {
    font-family: 'Agbalumo';
    font-size: 36pt;
}
main, header, footer, nav ul {
    max-width: 90rem;
    margin: 0 auto 0 auto;
}
main {
    background-color: rgb(122, 180, 5);
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */

header {
   /*background-image: url("../img/polacks.jpg");
    background-size: cover;*/
    overflow: hidden;
    width: 100%;
    height: 15rem;
    position: relative;
    
      
}
header img {
    margin: 0rem;
    opacity: 0.5;
    width:100%;
    height:auto;

}

header h1 {
    width:70%;
    margin: 0 auto;
    text-align: center;
    position: absolute;
    padding: 0rem;
    top:10%;
    left:15%;


}

nav ul {
    display: grid;
    grid-template-columns: repeat(auto-fill, 9.25em);
    gap: 1rem;
    padding: 0;
}

nav li {
    display: block;
    background-color: rgb(128, 128, 128);
    padding: 1rem;
}

.Very-good {
    color: green;
}

.Master {
    color: green;
    font-weight: bold;
}
.obsIngredients {
    color: #741499
}
.obsIngredients {
    font-weight: bold;

}
#hamburgare{
    background-color: black;
    color: white;
    

}
button:hover{
    background-color: #d70877;
    cursor: pointer;

}
section {
    margin: 1rem;
    padding:1rem;
    border: 1rem dashed;
    
}
button {
    margin: 1rem;
}

#hamburgare div {
    margin-top: 1rem;
    margin-bottom: 1rem;
    padding: 1rem;
}

.wrapper {
    display: grid;
    grid-gap: 7%;
    grid-template-columns: 11rem 11rem 11rem;

}
  #map {
    width: 1920px;
    height: 1078px;
    background: url("/img/polacks.jpg");
    position:relative
  }

  #map div {
    position: absolute;
    background: black;
    color: white;
    border-radius: 10px;
    width:20px;
    height:20px;
    text-align: center;
  }

  #mapWrapper {
    width:50rem;
    height:50rem;
    overflow: scroll;
  }
</style>