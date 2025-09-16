<script setup>
import { ref, defineProps, defineEmits } from 'vue';

let emit = defineEmits(['editing', 'del', 'cart']);
let props = defineProps(['movie', 'cart']);

function editFn() {
    emit('editing');
}

function deleteFn(){
    emit('del', props.movie.id);
}

function addToCart(){
    emit('cart', props.movie.id);
}


</script>

<template>
    <div>
        <p><span>Название фильма: {{ movie.title ? movie.title : "Не задано"}}</span> | <span>Год выпуска: {{ movie.year ? movie.year : "Не задано"}}</span></p>
        <p><span>Жанр: {{ movie.genre ? movie.genre : "Не задано"}}</span> | <span>Рейтинг: {{ movie.rating }}</span></p>
        <p><span>Просмотрено: {{ movie.isWatched == "isWatched" ? "Да" : "Нет"}}</span> | <span>Любимое: {{ movie.isFavorite == "isFavorite" ? "Да" : "Нет"}}</span></p> 
        <button class="change" @click="editFn">Изменить</button> <button class="delete" @click="deleteFn">Удалить</button> <button class="cartButton" @click="addToCart" :disabled="cart[movie.id]?.isDisabled">{{ cart[movie.id] ? '✅' : 'Добавить в корзину' }}</button>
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

.change {
    margin-left: 30px;
}

.delete{
    border-radius: 5px;
    color: #FFFFFF;
    background-color: #d30d0d;
}

.addButton{
    border-radius: 5px;
    color: #FFFFFF;
    background-color: #2da11b;
}

p {
    margin-left: 30px;
}
</style>