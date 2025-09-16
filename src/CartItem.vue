<script setup>
import { defineProps, defineEmits } from 'vue';

let emit = defineEmits(['del']);
let props = defineProps(['cartItem']);

function deleteCartItem(){
    emit('del', props.cartItem.id);
}


</script>

<template>
    <div>
        <p><span>Название фильма: {{ cartItem.title ? cartItem.title : "Не задано"}}</span> | <span>Год выпуска: {{ cartItem.year ? cartItem.year : "Не задано"}}</span></p>
        <p><span>Жанр: {{ cartItem.genre ? cartItem.genre : "Не задано"}}</span> | <span>Рейтинг: {{ cartItem.rating }}</span></p>
        <p><span>Просмотрено: {{ cartItem.isWatched == "isWatched" ? "Да" : "Нет"}}</span> | <span>Любимое: {{ cartItem.isFavorite == "isFavorite" ? "Да" : "Нет"}}</span></p>
        <button class="delete" @click="deleteCartItem">Удалить</button>
    </div>
</template>

<style scoped>
div {
    width: 900px;
    height: 220px;
    background-color: #533dc6;
    color: #FFFFFF;
    font-size: 20px;
    border-radius: 10px;
}

.delete{
    margin-left: 30px;
    border-radius: 5px;
    color: #FFFFFF;
    background-color: #d30d0d;
}

p {
    margin-left: 30px;
}
</style>