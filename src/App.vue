<script setup>
import { ref, reactive, computed, defineAsyncComponent } from 'vue';
import Movie from './Movie.vue';
import EditMovie from './EditMovie.vue';
import LoadingCartComponent from './LoadingCartComponent.vue';
import ErrorCartComponent from './errorCartComponent.vue';


let Cart = defineAsyncComponent({
  loader: () => import('./Cart.vue'),
  LoadingCartComponent: LoadingCartComponent,
  delay: 200,
  errorComponent: ErrorCartComponent,
  timeout: 3000
})

let id = 0;
let hidden = ref(true);
let hiddenCart = ref(true);
let movies = reactive([]);
let config = ref([]);
let cart = reactive([]);
let sortedMoviesDate = ref('');

let edit = ref(null);

let movie = ref({
  title: "",
  year: "",
  genre: "",
  rating: 0.0,
  isWatched: "Нет",
  isFavorite: "Нет"
});

function saveEdit(updateMovie, Id) {
    movies[Id] = updateMovie;
    edit.value = null;
}

function cancelEdit(){
    edit.value = null;
}

function addMovie() {
  movies.push({id: id++, ...movie.value});

  movie.value = {
    title: "",
    year: "",
    genre: "",
    rating: 0.0,
    isWatched: "isWatched",
    isFavorite: "isFavorite"
  };

  console.log(movies);
}

function editMovie(Id){
  edit.value = Id;
}

function deleteMovie(Id){
  movies.splice(Id, 1);
}

function addToCart(Id){
  cart.push({isDisabled: true, ...movies[Id]});
}

const totalMovies = computed(() => {
  return [...movies].length;
});

const watchedMovies = computed(() => {
  return [...movies].filter(movie => movie.isWatched == 'Да').length; 
});

const averageRating = computed(() => {
  let sumOfRatings = [...movies].reduce((acc, movie) => {
    return acc + movie.rating; 
  }, 0.0);

  return isNaN(sumOfRatings / [...movies].length) ? 0 : sumOfRatings / [...movies].length;
});

const computedMovies = computed(() => {
  let arr = [...movies];

  if(config.value.length > 0 || sortedMoviesDate.value !== ''){

    if(sortedMoviesDate.value == "По возрастанию"){
      arr.sort((a, b) => new Date(a.year) - new Date(b.year));
    } else if(sortedMoviesDate.value == "По убыванию"){
      arr.sort((a, b) => new Date(b.year) - new Date(a.year));
    }

    if(config.value.length > 0){
      return arr.filter(movie => {
      return config.value.every(prop => {
        for(const key in movie){
          if(movie[key] == prop) return true;
        } 
      });
    });
    } 

    return arr;
  }

  return arr;
});

</script>

<template>
  <div class="hat">
    <button class="add" @click="hidden = !hidden">Добавить фильм</button>
    <button class="cartAdd" @click="hiddenCart = !hiddenCart">Корзина</button>
    <div class="setter">
      <span>Общее количесво фильмов: {{ totalMovies }}</span>
      <br></br>
      <span>Количесво просмотренных фильмов: {{ watchedMovies }}</span>
      <br></br>
      <span>Средний рейтинг всех фильмов: {{ averageRating }}</span>
    </div>
    
  </div>
  <div :class="[ 'addMovieDiv', { hiddenDiv: hidden } ]">
    <label for="title">Название фильма: </label><input type="text" name="title" v-model="movie.title">
    <br></br>
    <label for="year">Год выходы: </label><input type="date" name="year" v-model="movie.year">
    <br></br>
    <label for="genre">Жанр фильма: </label><input type="text" name="genre" v-model="movie.genre">
    <br></br>
    <button class="addInDiv" @click="addMovie">Добавить</button>
  </div>

  <div class="filter">
    <div class="divFilter"><span>Фильтрация</span>
    <ul>
      <li>
        <input type="checkbox" id="isWatched" value="isWatched" v-model="config" />
      <label for="isWatched">Просмотрено</label>
      </li>
      <li>
        <input type="checkbox" id="isFavorite" value="isFavorite" v-model="config" />
        <label for="isFavorite">Добавлено в любимое</label>
      </li>
    </ul>

    <ul>
      <li>
        Дата
        <li>
        <input type="radio" id="sortUp" value="По возрастанию" v-model="sortedMoviesDate" />
        <label for="sortUp">По возрастанию</label>
        <br></br>
        <input type="radio" id="sortDown" value="По убыванию" v-model="sortedMoviesDate" />
        <label for="sortDown">По убыванию</label>
      </li>
      </li>
      
    </ul>
    </div>
  </div>

  <div class="movies" v-if="hiddenCart">
    <div class="divTitle"><span>Фильмы</span></div>

    <div class="innerMovies">

      <div v-for="movie in computedMovies">
        <Movie v-if="edit !== movie.id" 
              @editing="editMovie(movie.id)"
              @del="deleteMovie"
              @cart="addToCart"
              :movie="movie"
              :cart="cart"
              :key="movie.id">
        </Movie>

        <EditMovie v-else :movie="movie"
                  :movies="computedMovies"
                  @save="(updateMovie) => saveEdit(updateMovie, movie.id)"
                  @cancel="cancelEdit">

        </EditMovie>
      </div>
      
    </div>

  </div>

  <Cart v-else-if="!hiddenCart" :cart="cart">
    <template #title>
      Корзина
    </template>
  </Cart>

</template>

<style scoped>
.hat {
  width: 100%;
  height: 80px;
  background-color: #b35508;
}

.movies{
  position: absolute;
  left: 388px;
  width: 1095px;
  height: 630px;
  background-color: #ffffff;
  border: 3px solid #bd581e;
}

.innerMovies{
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

.filter{
  position: absolute;
  left: 0px;
  width: 390px;
  height: 630px;
  background-color: #ffffff;
  border: 3px solid #bd581e;
}

.divFilter{
  width: 100%;
  height: 50px;
  background-color: #830c0c;
}

.divFilter > span{
  width: 0px;
  height: 50px;
  margin-left: 35%;
  color: #FFFFFF;
}

.hiddenDiv{
  display: none;
}

.add {
  margin-left: 20px;
  margin-top: 20px;
  border-radius: 10px;
  background-color: #13bc13;
  color: #FFFFFF;
}

.cartAdd {
  margin-left: 30px;
  margin-top: 20px;
  border-radius: 10px;
  background-color: #13bc13;
  color: #FFFFFF;
}

.addMovieDiv > input {
  margin-top: 20px;
  margin-left: 20px;
}

.addMovieDiv > button {
  margin-top: 40px;
  margin-left: 20px;
}

.addMovieDiv > label {
  margin-left: 20px;
}

.addMovieDiv {
  position: absolute;
  top: 100px;
  left: 20px;
  z-index: 3;
  background-color: #533dc6;
  width: 550px;
  height: 250px;
  color: #FFFFFF;
  border-radius: 10px;
}

.setter{
  position: absolute;
  top: 10px;
  left: 1130px;
  font-size: 15px;
  color: #FFFFFF;
}
</style>
