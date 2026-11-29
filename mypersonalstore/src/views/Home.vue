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
            <div class="section1-button-container">
                <button class="section1-shop">Shop the colletion &rarr</button>
                <button class="section1-why">Why Mero</button>
            </div>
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
    }

    .section1-left-side span{
        color: #FF5A36;
        font-style: italic;
    }

    .section1-left-side{
        margin-left: 100px;
        justify-content: center;
        width: 50%;
        height: 100vh;
        /* width: 1000px; */
        display: flex;
        overflow: hidden;
        flex-direction: column;
    }

    .section1-left-side p{
        color: rgb(173, 171, 171);
        font-family: 'Plus Jakarta Sans', sans-serif;
        font-size: 0.8rem;
        font-weight: 600;
        letter-spacing: -0.01em;
        padding: 20px;
    }

    .section1-left-side h1{
        font-weight: 400;
        line-height: 0.88; 
        letter-spacing: -0.03em; 
        font-family: 'Playfair Display', Georgia, serif;
        font-size: 150px;
        color: #162623;
    }

    .section1-button-container{
        font-family: 'Plus Jakarta Sans', sans-serif;
        display: flex;
        gap: 5px;
        justify-content: left;
    }

    .scection1-shop{
        word-spacing: 2px;
        letter-spacing: -0.01em;
        text-transform: none;
        color: white;
        border: 1px solid black;
        background-color: #1C1C1C;
        font-size: 13px;
        font-weight: 600;
        width: 200px;
        padding: 10px;
        border-radius: 20px; 
    }




    .section2-right-side{
        width: 50%;
        width: 400px;
        height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
    }

    .section2-right-side img{
        width: 100%;
        height: 100%;
        object-fit: contain;
    }

    
</style>


