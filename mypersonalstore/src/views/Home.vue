<script setup>
import HomePicture from '../assets/homepicture.avif';
</script>

<template>
    <div class="section1-container">
        <div class="section1-left-side">
            <p>THE NEW EVERYDAY</p>
            <h1>
                Good<br> things,<br> <span>Beautifully</span><br> chosen.
            </h1>
            <p>Thoughtful pieces for home, wardrobe, and everywhere in between. Selected for the wayyou really live</p>
            <button>Shop the colletion &rarr</button>
            <button>Why Mero</button>
        </div>
        <div class="section2-right-side">
            <div class="section2-image">
                <img :src="HomePicture" alt="">  
            </div>
        </div>
    </div>
</template>

<style scoped>
    /* Section 1 styling */

    .section1-container{
        display: flex;
        justify-content: center;
        text-align: center;
    }

    .section1-left-side span{
        color: #FF5A36;
        font-style: italic;
    }

    .section1-left-side h1{
        font-size: 8rem;
    }

    .section1-left-side{
        padding: 20px;
    }









    .section2-right-side{
        width: 300px;
        object-fit: cover;
    }

    
</style>


