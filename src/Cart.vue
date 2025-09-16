<script setup>
import { defineProps } from 'vue';
import CartItem from './CartItem.vue';

let props = defineProps(['cart']);

function deleteCartItem(Id){
  props.cart.splice(Id, 1);
}

</script>

<template>
<div class="cart">
    <div class="divTitle"><span><slot name="title"></slot></span></div>

    <div class="innerCartItems">

      <div v-for="cartItem in cart">
        <CartItem @del="deleteCartItem"
              :cartItem="cartItem"
              :key="cartItem.id">
        </CartItem>
      </div>
      
    </div>
</div>
</template>

<style scoped>
.cart{
  position: absolute;
  left: 388px;
  width: 1095px;
  height: 630px;
  background-color: #ffffff;
  border: 3px solid #bd581e;
}

.innerCartItems{
  width: 1095px;
  height: 580px;
  background-color: #ffffff;
  overflow: auto;
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: space-around;
}

.divTitle{
  width: 100%;
  height: 50px;
  background-color: #830c0c;
}

.divTitle > span{
  width: 0px;
  height: 50px;
  margin-left: 45%;
  color: #FFFFFF;
}
</style>