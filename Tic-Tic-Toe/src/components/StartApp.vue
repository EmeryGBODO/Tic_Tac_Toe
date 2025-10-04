<script setup>
import { ref } from 'vue';


const nombreJoueurs = ref('1 joueur');
const namejoueur = ref('');
const namejoueur1 = ref('A');
const namejoueur2 = ref('B');
const nombreManches= ref(1);
const emit = defineEmits(['form']);
function formfunction() {
    emit('form', { nombreJoueurs, nombreManches, namejoueur, namejoueur1, namejoueur2 });
}
</script>

<template>
    <div
        class="relative flex flex-col font-[cursive] gap-10  text-white mx-auto items-center justify-center bg-black/80">
        <form class=" flex flex-col justify-center items-center bg-[url('../assets/tic-tac-toe.png')] bg-center w-[50vw] h-[100vh] " @submit.prevent="formfunction()">
            <div class="relative z-50 flex flex-col justify-center items-center gap-10">
                <legend class="text-6xl ">TIC-TAC-TOE</legend>
                <div class="flex gap-2 items-center ">
                    <label class="font-bold text-2xl" for="select">Nombre de joueurs:</label>
                    <select name="nbj" id="select" value="" class="bg-black/70 p-1" v-model="nombreJoueurs">
                        <option class="font-bold" value="1 joueur" selected>1 joueur</option>
                        <option class="font-bold" value="2 joueurs">2 joueurs</option>
                    </select>
                </div>
                <div v-if="nombreJoueurs == '2 joueurs'" class="flex flex-col">
                    <div class=""><label class="font-bold text-2xl" for="">Joueur 1:</label><input
                             required class=" bg-black/70 text-center w-50 h-8 text-xl" type="text" placeholder="Nom du joueur 1"
                            v-model="namejoueur1"></div>
                    <div class=""><label class="font-bold text-2xl" for="">Joueur 2:</label><input
                             required class=" bg-black/70 text-center w-50 h-8 text-xl" type="text" placeholder="Nom du joueur 2"
                            v-model="namejoueur2"></div>
                </div>
                <div v-else class="">
                    <label class="font-bold text-2xl" for="">Joueur:</label>
                    <input required class="  bg-black/70 text-center w-50 h-8 text-xl" type="text" placeholder="Nom du joueur"
                        v-model="namejoueur">
                </div>
                <div>
                    <label class="font-bold text-2xl" for="nbm">Nombre de manches:</label>
                    <input required class=" w-10 bg-black/70 text-center" type="number" min="1" v-model="nombreManches">
                </div>
                <div class="flex justify-center">
                    <button class="w-fit text-xl text-white font-bold bg-[#908a0c] p-2">Jouer</button>
                </div>
            </div>

            <div class="absolute inset-0 bg-black/50 w-full h-full"></div>
        </form>
    </div>
</template>

<style scoped></style>