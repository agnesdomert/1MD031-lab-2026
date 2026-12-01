<template>


  <header>
            <img src="/img/Restaurang2.png" id="header">
            <h1>Domert burgers, dom bästa burgarna i stan!</h1>
  </header>


  <main>


        <section id="menusection">
          <h2> Meny </h2>
            <p>Vad är du sugen på idag?</p>
            <div class="wrapper">
              <Burger
                v-for="item in burgers"
                  v-bind:key="item.name"
                  v-bind:burger="item"
                  v-on:orderedBurger="addToOrder($event)"
              />
            </div>
        </section>


        <section id="customer">
          <h2>Kunduppgifter</h2> 
            <h3>Vem är du och hur kan vi nå dig?</h3>
          <form>
            <p>
              <label for="fullname">Fullständigt namn</label><br>
              <input type="text" id="fullname" v-model="fn" required="required" placeholder="För- och efternamn">
            </p>
            <p>
              <label for="email">E-post</label><br>
              <input type="email" id="email" v-model="em" required="required" placeholder="E-postadress">
            </p>
            <!-- <p>
              <label for="street">Adress</label><br>
              <input type="text" id="street" v-model="sn" required="required" placeholder="Gatunummer">
            </p>
            <p>
              <input type="number" id="housenumber" v-model="hn" required="required" placeholder="Husnummer">
            </p>-->
            <p>
              <label for="pay">Betalningsmetod</label><br>
              <select id="pay" v-model="p" required="required">
                <option>Kredit- eller kontokort</option>
                <option>Klarna</option>
                <option>Swish</option>
              </select>
            </p> 
            <p>
              <label for="gender">Kön</label><br>
              <label for="gender">Kvinna</label><input type="radio" id="gender" v-model="g" value="kvinna">
              <label for="gender">Man</label><input type="radio"id="gender" v-model="g" value="man">
              <label for="gender">Annat</label><input type="radio" id="gender" v-model="g" value="annat">
              <label for="gender">Vill inte ange</label><input type="radio" id="gender" v-model="g" value="nej">
            </p>
          </form>


          <div>
            Vart vill du att vi levererar din beställning? Klicka på kartan för att ange plats.
          <div id="map">
            <div id="dots" v-on:click="setLocation">
              <div 
                  v-if="lastOrder" 
                    v-bind:style="{ left: lastOrder.details.x + 'px', top: lastOrder.details.y + 'px'}"
              >
              T
              </div>
            </div>
          </div>
          </div>


          <button type="sendform" v-on:click="addOrder">
              Send Info
          </button>
    </section>


  </main>
    <hr>
    <footer>
    </footer>
    
    
</template>

<script>
import Burger from '../components/OneBurger.vue'
import menu from '../assets/menu.json'
import io from 'socket.io-client'

const socket = io("localhost:3000");

/*function MenuItem(name, img, gluten, egg, lactose, vegetarian){
    this.name=name;
    this.img=img;
    this.gluten=gluten;
    this.egg=egg;
    this.lactose=lactose;
    this.vegetarian=vegetarian;
  }

  let menuitems = [
    new MenuItem("Tryffelitryff", "", true, true, true, false),
     new MenuItem("Jappaleno", "/img/Burgare2.png", true, true, true, false),
    new MenuItem("Hallouuumi", "/img/Burgare3.png", true, false, true, true)
  ];
 console.log(menuitems);*/

export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers:menu,
      sn:"",
      hn:"",
      em:"",
      fn:"",
      g:"",
      p:"",
      orderedBurgers:{},
      lastOrder:null
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addToOrder: function (orderInfo) {
    this.orderedBurgers[orderInfo.name] = orderInfo.amount;
    },
    addOrder: function(){
      console.log("Namn:",this.fn,
      "E-post:",this.em,
      "Adress:",this.sn, this.hn,
      "Gender:",this.g,
      "Betalningsmetod:",this.p,
      "Beställning:", this.orderedBurgers,
      "Plats:", this.lastOrder.location
    )
      socket.emit("addOrder", {orderId: this.getOrderNumber(),
                               location:{ x: this.lastOrder.details.x,
                                          y: this.lastOrder.details.y},
                               orderItems: this.orderedBurgers,
                               details: {name: this.fn,
                                         email: this.em,
                                         gender: this.g,
                                         payment: this.p}
                              })
    },
    setLocation: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      const x = event.clientX - 10 - offset.x;
      const y = event.clientY - 10 - offset.y;
      const orderId = this.getOrderNumber();
      const order = { orderId: orderId,
                      details: { x: x,
                                 y: y  },
                      };
      this.lastOrder = order;
    },
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=BBH+Bogle&family=Bowlby+One+SC&family=Noto+Sans+Symbols+2&display=swap');

header {
    margin: 2em 4em;
    height: 24em;
    overflow: hidden;
}

body {
    font-size: 14pt; font-family: "Bowlby One SC", sans-serif; font-weight: 100; font-style: normal;
    --text-color: #669E63;
}

h1 {
    font-size: 36pt; font-family: "Bowlby One SC", sans-serif; font-weight: 400; font-style: normal;
    position:absolute;
    margin-top: -12em;
    margin: -12em 2em 0 2em;
    text-align: center;
}
p,ul {
    font-family:"Noto Sans Symbols 2", sans-serif;
    color: var(--text-color);
}

section {
    margin: 2em 4em;
    border: 5px dashed var(--text-color);
    padding: 4em;
}
.wrapper {
     display: grid;
     grid-template-columns: 33% 33% 33%;
 }
#header{
    opacity: 0.5;
    width:100%;
    height: auto;
}
 #menusection{
    background-color: #4F3F3E;
    color: white;
}
#map {
  position: relative;  
  width: 60em;
    height: 30em;
    overflow: scroll;
  }
#dots {
    position: relative;
    width:1920px;
    height: 1078px;
    background: url("/img/polacks.jpg");
  }
#dots div {
    position: absolute;
    background: black;
    color: white;
    border-radius: 10px;
    width:20px;
    height:20px;
    text-align: center;
  }
button{
    margin: 4em 0em;
    background-color: #BCC07B;
}
button:hover {
    background-color: green;
    cursor:pointer;
}

</style>