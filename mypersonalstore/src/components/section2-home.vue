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
            <!-- <button>Shop All &rarr;</button> -->
        </div>
        <div class="section2-items">
            <div class="section2-cards-container">
                <div class="section2-card">
                    <img src="../assets/picture1.avif" alt="">
                    <p>Accessories</p>
                    <p>Solstice Sunglasses</p>
                    <p>78$</p>
                </div>
                <div class="section2-card">
                    <img src="../assets/picture2.avif" alt="">
                    <p>Jewelry</p>
                    <p>Luna Pearl Drops</p>
                    <p>56$</p>
                </div>
                <div class="section2-card">
                    <img src="../assets/picture3.avif" alt="">
                    <p>Home</p>
                    <p>Sunday Table Set</p>
                    <p>94$</p>
                </div>
                <div class="section2-card">
                    <img src="../assets/picture4.avif" alt="">
                    <p>Accessories</p>
                    <p>Studio Timepiece</p>
                    <p>128$</p>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.section2-container{
    display: flex;
    justify-content: center;
}

.section2-header{
    display: flex;
    padding: 20px;
    text-align: center;
}

.section2-header p{
    color: #FF5A36;
    text-transform: uppercase;
    font-weight: 700;
}

.section2-items {
    justify-content: center;
    display: flex;
    gap: 10px;
    flex-direction: row;
}

.section2-cards-container{
    display: flex;
    justify-content: center;
    gap: 10px;
    flex-wrap: wrap;
}

.section2-card{
    width: 250px;
    height: auto;
    object-fit: cover;
    border: 10px;
    padding: 10px;
    border: 1px solid black;
}
</style>