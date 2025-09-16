<script setup>
import { ref, defineProps, defineEmits, watch } from 'vue';

let emit = defineEmits(['save', 'cancel']);
let props = defineProps(['movie', 'movies']);

let editingObj = ref({});

editingObj.value = {...props.movie};

function saveEdit() {
    emit('save', { ...editingObj.value });
}

function cancelEdit(){
    emit('cancel');
}

watch(props.movies, () => {
    localStorage.setItem(`movie-${editingObj.id}`, JSON.stringify(editingObj.value));
})
</script>

<template>
<div>
    <label for="title">Название фильма: </label><input type="text" name="title" v-model="editingObj.title">
    <br></br>
    <label for="year">Год выхода: </label><input type="date" name="year" v-model="editingObj.year">
    <br></br>
    <label for="genre">Жанр фильма: </label><input type="text" name="genre" v-model="editingObj.genre">
    <br></br>
    <label for="isWatched">Просмотрено: </label><select name="genre" v-model="editingObj.isWatched">
        <option value="isWatched">Да</option>
        <option value="isNotWatched">Нет</option>
    </select>
    <br></br>
    <label for="isFavorite">Любимое: </label><select name="genre" v-model="editingObj.isFavorite">
        <option value="isFavorite">Да</option>
        <option value="isNotFavorite">Нет</option>
    </select>
    <br></br>
    <button @click="saveEdit">Сохранить</button> <button @click="cancelEdit">Отменить</button>
</div>
</template>

<style scoped>
div{
    background-color: #95420f;
    width: 500px;
    height: 300px;
    font-size: 20px;
    padding-left: 20px;
    padding-top: 20px;
    border-radius: 10px;
    color: #FFFFFF;
}

div > input{
    margin-top: 20px;
}

div > button{
    margin-top: 10px;
}
</style>