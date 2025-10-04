<script setup>
import { ref } from 'vue';
import StartApp from './StartApp.vue';


const cases = ref(['', '', '', '', '', '', '', '', '']);
const pieces = ref(['O', 'X']);
const joueur1 = ref([]);
const joueur2 = ref([]);
const piece = ref([]);
const count = ref(1);
const formInfo = ref();
const gagner = ref();
const coup = ref(0);
const scoreJoueur1 = ref(0);
const scoreJoueur2 = ref(0);
const manche = ref(1);

// function combinaisons(tableau) {
//     let result = [];
//     for (let i = 0; i < tableau.length; i++) {
//         for (let j = i + 1; j < tableau.length; j++) {
//             for (let k = j + 1; k < tableau.length; k++) {
//                 let t = [tableau[i], tableau[j], tableau[k]].sort((a, b) => a - b);
//                 result.push(t);
//             }
//         }
//     }
//     return result;
// }
function combinaisons(tableau) {
    let result = [];
    for (let i = 0; i < tableau.length; i++) {
        for (let j = i + 1; j < tableau.length; j++) {
            for (let k = j + 1; k < tableau.length; k++) {

                result.push([tableau[i], tableau[j], tableau[k]]);
            }
        }
    }
    return result;
}

// function affichePiece(index) {

//     if (count.value % 2 != 0) {
//         piece.value[index] = pieces.value[0]
//         joueur1.value.push(index);
//         console.log(joueur1.value);

//         if (joueur1.value.length > 2) {
//             let combin1 = combinaisons(joueur1.value);
//             console.log(combin1);

//             for (let i = 0; i < combin1.length; i++) {


//                 if (combin1[i][1] + (combin1[i][1] - combin1[i][0]) == combin1[i][2] && combin1[i].join() != [1, 2, 3].join() && combin1[i].join() != [2, 3, 4].join() && combin1[i].join() != [4, 5, 6].join() && combin1[i].join() != [5, 6, 7].join() && combin1[i].join() != [0, 2, 4].join() && combin1[i].join() != [4, 6, 8].join()) {
//                     console.log(combin1[i]);

//                     console.log('Le joueur 1 a gagné');
//                 }
//             }
//         }
//     } else {
//         piece.value[index] = pieces.value[1];
//         joueur2.value.push(index);
//         console.log(joueur2.value);

//         if (joueur1.value.length > 2) {
//             let combin2 = combinaisons(joueur2.value);
//             console.log(combin2);

//             for (let i = 0; i < combin2.length; i++) {

//                 if (combin2[i][1] + (combin2[i][1] - combin2[i][0]) == combin2[i][2] && combin2[i].join() != [1, 2, 3].join() && combin2[i].join() != [2, 3, 4].join() && combin2[i].join() != [4, 5, 6].join() && combin2[i].join() != [5, 6, 7].join()  && combin2[i].join() != [0, 2, 4].join() && combin2[i].join() != [4, 6, 8].join()) {
//                     console.log('Le joueur 2 a gagné');

//                 }
//             }
//         }
//     }
//     count.value++;
// }
function combinGagnant(combin) {
    for (let i = 0; i < combin.length; i++) {
        if ((combin[i][1][0] - combin[i][0][0]) * (combin[i][2][1] - combin[i][1][1]) == (combin[i][2][0] - combin[i][1][0]) * (combin[i][1][1] - combin[i][0][1])) {
            return true;
        }

    }
    return false;
}

function affichePiece(index) {
    console.log(!gagner.value);
    console.log(count.value);
    
count.value==9 && !gagner.value?gagner.value='Match null':0;
    if (count.value % 2 != 0) {
        piece.value[index] = pieces.value[0]
        joueur1.value.push([index % 3, Math.floor(index / 3)]);
        // console.log(joueur1.value);


        if (joueur1.value.length > 2) {
            let combin1 = combinaisons(joueur1.value);
            // console.log(combin1);

            if (combinGagnant(combin1)) {
                gagner.value = formInfo.value.namejoueur1;
                coup.value = joueur1.value.length;
                scoreJoueur1.value++;

            }
        }
    }
    else {
        piece.value[index] = pieces.value[1]
        joueur2.value.push([index % 3, Math.floor(index / 3)]);

        if (joueur2.value.length > 2) {
            let combin2 = combinaisons(joueur2.value);
            if (combinGagnant(combin2)) {
                gagner.value = formInfo.value.namejoueur2;
                coup.value = joueur2.value.length;
                scoreJoueur2.value++;

            }
        }

    }
    count.value++;
    
}

function nextManche() {
    manche.value != formInfo.value.nombreManches ? manche.value++ : 0;
    piece.value = [];
    joueur1.value = [];
    joueur2.value = [];
    gagner.value = null;
    count.value = 1;
}
function reprendrePartie(){
    piece.value = [];
    joueur1.value = [];
    joueur2.value = [];
    gagner.value = null;
    count.value = 1;
    manche.value=1;
}
function quitter(){
    formInfo.value=null
    piece.value = [];
    joueur1.value = [];
    joueur2.value = [];
    gagner.value = null;
    count.value = 1;
    manche.value=1;
}
</script>

<template>

    <StartApp v-if="!formInfo" @form="(msg) => formInfo = msg" />
    <div v-if="formInfo" class=" flex flex-col justify-center h-[100vh] bg-black/80">

        <div
            class="bg-[url('https://i.pinimg.com/736x/80/65/ae/8065ae9c0dabb6d811c31c7f9a450834.jpg')] mx-auto w-fit h-fit ">
            <div class="flex items-center bg-[#908a0c] h-20  bg-auto">
               
                    <img class="w-25" src="../assets/tic-tac-toe.png" alt="">
                    <h1 class="font-bold text-2xl ">TIC-TAC-TOE</h1>
                
                
            </div>
            <div class="flex items-center gap-10 p-10 w-fit h-fit my-auto mx-auto ">
                <div class="w-80 h-150 ">
                    <p class="text-white text-2xl font-bold mb-10">Manche: {{ manche }} / {{ formInfo.nombreManches }}
                    </p>
                    <div class="text-white font-bold">
                        <h1 class="text-5xl text-center mb-5">Stats</h1>
                        <div class="flex flex-col gap-10" v-if="formInfo.nombreJoueurs == '1 joueur'">
                            <h2 class="text-2xl">(<span class="text-blue-700 text-shadow-2xs">{{ pieces[0]
                                    }}</span>)Joueur:<span class="text-blue-700">{{ formInfo.namejoueur }}</span></h2>
                            <p>Tentative: {{ joueur1.length }}</p>
                            <p class="">Score: </p>
                        </div>
                        <div class="flex flex-col gap-10" v-else>
                            <div>
                                <h2 class="text-2xl">(<span class="text-blue-700 text-shadow-2xs">{{ pieces[0]
                                        }}</span>)Joueur1:<span class="text-blue-700">{{ formInfo.namejoueur1 }}</span>
                                </h2>

                                <p>Tentative: {{ joueur1.length }}</p>
                                <p class="">Score: {{ scoreJoueur1 }}</p>
                            </div>
                            <div>
                                <h2 class="text-2xl">(<span class="text-red-500">{{ pieces[1] }}</span>)Joueur2:<span
                                        class="text-red-500">{{ formInfo.namejoueur2 }}</span></h2>
                                <p>Tentative: {{ joueur2.length }}</p>
                                <p>Score: {{ scoreJoueur2 }}</p>
                            </div>
                        </div>
                    </div>
                    <div class=" flex flex-col items-center text-white font-bold text-xl mt-15">
                        <button @click="piece = []; joueur1 = []; joueur2 = []; gagner = null; count = 1; manche = 1"
                            class=" font-['cursive'] bg-[#908a0c] w-fit p-2 text-center">Recommencer</button>

                    </div>
                </div>

                <div class="w-150 flex justify-center items-center rounded-2xl ">
                    <div class="relative flex flex-wrap ">
                        <p class="inset-shadow-sm inset-shadow-[#5e432c] myclass cursor-pointer text-8xl flex justify-center items-center text-white"
                            v-for="(caase, index) in cases" :key="index" @click="!piece[index] && affichePiece(index)">
                        <div class="h-[93%] w-[93%]  text-center flex items-center justify-center"
                            :class="[piece[index] == 'X' && piece[index] ? ' bg-red-500 ' : piece[index] == 'O' && piece[index] ? 'bg-blue-700 ' : 0]">
                            <span class="text-white text-shadow-black text-shadow-2xs">{{ piece[index] }}</span>
                        </div>
                        </p>
                        <div v-if="gagner" class="absolute inset-0 flex flex-col gap-8 justify-center items-center text-4xl text-center text-white bg-black/70">
                            <div v-if="gagner!='Match null'">
                                <p class="text-[#908a0c] font-bold">BRAVO!🎉🎉</p>
                                <p class="font-bold">Le joueur <span
                                        :class="[gagner == formInfo.namejoueur1 ? 'text-blue-800' : 'text-red-500']">{{
                                            gagner
                                        }}</span> a remporté cette manche en {{ coup }} tentatives</p>
                            </div>
                            <div v-else >
                                <p class="text-orange-600 text-3xl font-bold">Match null😕 </p>
                            </div>
                            <div class="flex gap-10">
                                <button class=" bg-red-600 p-1 text-xl" @click="quitter()">Quitter</button>
                                <button v-if="manche != formInfo.nombreManches" @click="nextManche()" class="bg-[#908a0c] p-1 text-xl">Manche Suivante</button>
                                <button v-if="manche == formInfo.nombreManches" @click="reprendrePartie()" class="bg-[#908a0c] p-1 text-xs font-bold">Reprendre la partie</button>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>
</template>

<style scoped>
@import "tailwindcss";
@tailwindcss utilities;

@layer utilities {
    .myclass {
        @apply w-50 border-4 border-black/70 h-50
    }

}
</style>