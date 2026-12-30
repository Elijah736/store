<script setup>
import picture1 from '../assets/picture1.avif';
import picture2 from '../assets/picture2.avif';
import picture3 from '../assets/picture3.avif';
import picture4 from '../assets/picture4.avif';
</script>

<template>
    <div class="section2-container">
        <div class="section2-header">
            <p>picked for you</p>
            <h1>Worth Keeping Close.</h1>
            <button class="section2-button">Shop All &rarr;</button>
        </div>
        <div class="section2-items">
            <div class="section2-cards-container">
                <div class="section2-card">
                    <img src="../assets/picture1.avif" alt="">
                    <p class="section2-product-class">Accessories</p>
                    <p class="section2-product-name">Solstice Sunglasses</p>
                    <p class="section2-product-price">78$</p>
                </div>
                <div class="section2-card">
                    <img src="../assets/picture2.avif" alt="">
                    <p class="section2-product-class">Jewelry</p>
                    <p class="section2-product-name">Luna Pearl Drops</p>
                    <p class="section2-product-price">56$</p>
                </div>
                <div class="section2-card">
                    <img src="../assets/picture3.avif" alt="">
                    <p class="section2-product-class">Home</p>
                    <p class="section2-product-name">Sunday Table Set</p>
                    <p class="section2-product-price">94$</p>
                </div>
                <div class="section2-card">
                    <img src="../assets/picture4.avif" alt="">
                    <p class="section2-product-class">Accessories</p>
                    <p class="section2-product-name">Studio Timepiece</p>
                    <p class="section2-product-price">128$</p>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>


.section2-container{
    background-color: #F9F6F0;
    padding-top: 100px;
    display: flex;
    justify-content: center;
    flex-direction: column;
}

.section2-header{
    padding: 10px;
    text-align: left;
    margin-left: 170px;
}

.section2-button{
    padding-top: 20px;
    border: none;
    background-color: #F9F6F0;
    border-bottom: 1px solid #162623;
    padding: 5px;
    font-family: 'Plus Jakarta Sans', sans-serif;
    letter-spacing: 0.1cap;
}

.section2-button:hover{
    cursor: pointer;
}

.section2-header h1{
    font-size: 70px;
    font-family: 'Playfair Display', Georgia, serif;
    color: #162623;
    font-weight: 500;
}

.section2-header p{
    font-family: 'Plus Jakarta Sans', sans-serif;
    color: #FF5A36;
    text-transform: uppercase;
    font-weight: 600;
    font-size: 12px;
    letter-spacing: 0.5cap;
}

.section2-items {
    justify-content: center;
    display: flex;
    flex-direction: row;
}

.section2-cards-container{
    padding: 50px;
    display: flex;
    justify-content: center;
    gap: 50px;
    flex-wrap: wrap;
}

.section2-card{
    display: flex;
    justify-content: center;
    flex-direction: column;
    overflow: hidden;
    width: 350px;
    height: auto;
    object-fit: cover;
    /* padding: 10px; */
}

.section2-product-class{
    text-transform: uppercase;
    color: gray;
    font-family: 'Plus Jakarta Sans', sans-serif;
    letter-spacing: 0.1cap;
    padding: 5px;
    font-size: 10px;
    font-weight: 600;
    padding-top: 10px;
    /* margin-bottom: 10px; */
}

.section2-product-name{
    /* margin-bottom: 10px; */
    color: #162623;
    padding: 5px;
    font-size: 20px;
    font-family: 'Playfair Display', Georgia, serif;
}

.section2-product-price{
    padding: 5px;
    color: #162623;
    font-size: 20px;
    font-family: 'Playfair Display', Georgia, serif;
}

.section2-card img{
    /* margin-bottom: 20px; */
    display: flex;
    flex-direction: column;
    justify-content: center;
    border-radius: 20px;
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: transform 0.3s ease;
    cursor: pointer;
}

.section2-card img:hover{
    transform: scale(1.06);
}



/* Responsiveness */


@media (max-width: 990px) {
    .section2-container {
        padding-top: 64px;
    }

    .section2-header {
        margin-left: 0;
        padding: 0 24px;
        text-align: center;
    }

    .section2-header h1 {
        font-size: 48px;
    }

    .section2-cards-container {
        width: 100%;
        padding: 36px 24px;
        gap: 28px;
    }

    .section2-card {
        width: calc(50% - 14px);
    }
}

@media (max-width: 600px) {
    .section2-container {
        padding-top: 48px;
    }

    .section2-header {
        padding: 0 16px;
    }

    .section2-header h1 {
        font-size: 36px;
        line-height: 1.05;
    }

    .section2-header p {
        letter-spacing: 0.25em;
    }

    .section2-cards-container {
        padding: 28px 16px;
        gap: 24px;
    }

    .section2-card {
        width: 100%;
    }

    .section2-card img {
        width: 100%;
        height: auto;
    }

    .section2-product-name,
    .section2-product-price {
        font-size: 18px;
    }
}

@media (max-width: 480px) {
    .section2-header h1 {
        font-size: 32px;
    }

    .section2-button {
        font-size: 13px;
        padding: 8px 4px;
    }
}

</style>