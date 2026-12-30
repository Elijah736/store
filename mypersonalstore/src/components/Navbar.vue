<template>
  <div class="NavbarContainer">
    <div class="storelogo">
      <h1>MERO<span>.</span></h1>
    </div>

    <!-- Mobile Hamburger Button -->
    <button class="hamburger" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle Menu">
      <i :class="isMenuOpen ? 'fa-solid fa-xmark' : 'fa-solid fa-bars'"></i>
    </button>

    <!-- Navigation Links -->
    <nav :class="{ 'nav-open': isMenuOpen }">
      <ul class="NavbarList">
        <li><router-link to="/" @click="isMenuOpen = false">Home</router-link></li>
        <li><router-link to="/products" @click="isMenuOpen = false">Products</router-link></li>
        <li><router-link to="/about" @click="isMenuOpen = false">About</router-link></li>
        <li><router-link to="/contact" @click="isMenuOpen = false">Contact</router-link></li>
      </ul>
    </nav>

    <div class="storecart">
      <button class="cartbutton">
        <i class="fa-solid fa-bag-shopping"></i> 
        <span class="cart-text">View Cart</span> 
        <span class="cartspan">0</span>
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const isMenuOpen = ref(false);
</script>

<style scoped>
.NavbarContainer {
  padding: 20px 40px;
  display: flex;
  flex-direction: row;
  justify-content: space-between; /* Replaces fixed gap: 500px so it scales smoothly */
  align-items: center;
  background-color: #F9F6F0;
  border-bottom: 1px solid rgb(231, 231, 231);
  position: relative;
}

.NavbarList {
  font-size: 13px;
  font-weight: 600;
  color: #162623;
  letter-spacing: -0.01em;
  font-family: 'Plus Jakarta Sans', sans-serif;
  display: flex;
  flex-direction: row;
  gap: 24px;
  list-style: none;
  margin: 0;
  padding: 0;
}

.NavbarList a {
  text-decoration: none;
  color: inherit;
}

.storelogo h1 {
  color: #1C1C1C;
  margin: 0;
}

.storelogo span {
  color: #FF5A36;
}

.storecart button {
  font-family: 'Plus Jakarta Sans', sans-serif;
  word-spacing: 2px;
  letter-spacing: -0.01em;
  color: #162623;
  border: 1px solid #162623;
  background-color: #F9F6F0;
  font-size: 13px;
  font-weight: 600;
  padding: 10px 18px;
  border-radius: 20px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.2s ease;
}

.storecart button:hover {
  background-color: #162623;
  color: white;
}

.cartspan {
  color: white;
  border-radius: 50%;
  padding: 2px 6px;
  font-size: 11px;
  background-color: #FF5A36;
}

.hamburger {
  display: none;
  background: none;
  border: none;
  font-size: 22px;
  color: #162623;
  cursor: pointer;
}

/* Tablet & Mobile Breakpoint */
@media (max-width: 760px) {
  .NavbarContainer {
    padding: 15px 20px;
  }

  .hamburger {
    display: block;
    order: 3; /* Places hamburger icon on the far right */
  }

  .storecart {
    order: 2;
    margin-left: auto;
    margin-right: 15px;
  }

  /* Compact cart button on small screens */
  .cart-text {
    display: none;
  }

  .storecart button {
    padding: 8px 12px;
  }

  /* Dropdown Navigation Menu */
  nav {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    width: 100%;
    background-color: #F9F6F0;
    border-bottom: 1px solid rgb(231, 231, 231);
    padding: 20px 0;
    z-index: 100;
  }

  nav.nav-open {
    display: block;
  }

  .NavbarList {
    flex-direction: column;
    align-items: center;
    gap: 18px;
    font-size: 15px;
  }
}
</style>
