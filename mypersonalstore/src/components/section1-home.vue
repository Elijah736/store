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
            <p>Thoughtful pieces for home, wardrobe, and everywhere in <br>between. Selected for the way you really live</p>
            <div class="section1-button-container">
                <button class="section1-shop-btn">Shop the collection &rarr;</button>
                <button class="section1-why-btn">Why Mero</button>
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
        /* background-color: #F6F1EA; */
        background-color: #F9F6F0;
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
        font-size: 1rem;
        letter-spacing: 0.1cap;
        word-spacing: 10%;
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
        gap: 10px;
        justify-content: left;
        padding: 20px;
    }

    .section1-shop-btn{
        word-spacing: 2px;
        letter-spacing: -0.01em;
        text-transform: none;
        color: white;
        border: 1px solid black;
        background-color: #162623;
        font-size: 13px;
        font-weight: 600;
        width: 200px;
        padding: 15px;
        border-radius: 30px;
        transition: transform 0.25s ease;
    }

    .section1-shop-btn:hover{
        transform: translateY(-6px);
        background-color: #FF5A36;
        border: 1px solid #FF5A36;
        color: white;
    }

    .section1-why-btn{
        word-spacing: 2px;
        letter-spacing: -0.01em;
        text-transform: none;
        color: #162623;
        border: 1px solid #162623;
        background-color: #F9F6F0;
        font-size: 13px;
        font-weight: 600;
        width: 100px;
        padding: 15px;
        border-radius: 30px;
    }

    .section1-why-btn:hover{
        background-color: #162623; 
        color: white;
    }




    .section2-right-side{
        width: 50%;
        height: 100vh;
        width: 900px;
        display: flex;
        justify-content: center;
        align-items: center;
        overflow: hidden;
    }

    .section2-right-side img{
        width: 100%;
        height: 100%;
        object-fit: contain;
    }

    
</style>


