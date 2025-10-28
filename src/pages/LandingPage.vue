<script setup>
import { ref } from 'vue';
// Assuming you have router imports setup for the links
// import { useRouter } from 'vue-router'; 

const menuOpen = ref(false);

const toggleMenu = () => {
  menuOpen.value = !menuOpen.value;
};

const closeMenu = () => {
  menuOpen.value = false;
};
</script>

<template>
  <div class="landing-page">
    <header class="landing-header">
      <nav class="landing-navbar">
        <div class="container">
          <div class="landing-nav-content">
            <!-- Logo -->
            <router-link to="/" class="landing-logo">TicketFlow</router-link>

            <!-- Hamburger Icon (Controls menuOpen state) -->
            <div 
              :class="['landing-hamburger', { 'active': menuOpen }]" 
              @click="toggleMenu"
            >
              <span></span>
              <span></span>
              <span></span>
            </div>

            <!-- Nav Buttons (Conditionally rendered/styled) -->
            <div :class="['landing-nav-buttons', { 'open': menuOpen }]">
              <router-link to="/login" class="btn-login" @click="closeMenu">Login</router-link>
              <router-link to="/signup" class="btn-start" @click="closeMenu">Get Started</router-link>
            </div>
          </div>
        </div>
      </nav>
    </header>

    <!-- Rest of your content goes here (Hero, Features, Footer, etc.) -->
    <main>
        <!-- Hero Section -->
        <section class="hero">
            <!-- Decorative elements and SVG wave -->
            <div class="circle-1" aria-hidden="true"></div>
            <div class="circle-2" aria-hidden="true"></div>
            <div class="container">
              <div class="hero-content">
                <h1>Manage Tickets Effortlessly</h1>
                <p>A simple, powerful ticket management system that keeps your team organized</p>
                <div class="hero-buttons">
                  <router-link to="/signup" class="hero-primary">Get Started Free</router-link>
                  <a href="#features" class="hero-secondary">Learn More</a>
                </div>
              </div>
            </div>
            <svg class="wave" viewBox="0 0 1440 120" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
              <path fill="#ffffff" d="M0,64L80,69.3C160,75,320,85,480,80C640,75,800,53,960,48C1120,43,1280,53,1360,58.7L1440,64L1440,120L1360,120C1280,120,1120,120,960,120C800,120,640,120,480,120C320,120,160,120,80,120L0,120Z"></path>
            </svg>
        </section>

        <!-- Features Section -->
        <section id="features" class="features">
            <div class="container">
                <h2>Why Choose TicketFlow?</h2>
                <div class="feature-grid">
                    <article class="feature-box">
                        <div class="feature-icon" aria-hidden="true">✓</div>
                        <h3>Simple & Intuitive</h3>
                        <p>Clean interface that anyone can use without training. Get started in minutes.</p>
                    </article>
                    <article class="feature-box">
                        <div class="feature-icon" aria-hidden="true">⚡</div>
                        <h3>Lightning Fast</h3>
                        <p>Quick ticket creation and updates. No lag, no waiting.</p>
                    </article>
                    <article class="feature-box">
                        <div class="feature-icon" aria-hidden="true">📊</div>
                        <h3>Real-time Stats</h3>
                        <p>Track your ticket status with live dashboard updates.</p>
                    </article>
                </div>
            </div>
        </section>

        <!-- Status Colors Section -->
        <section class="status-section">
            <div class="container">
                <h2>Clear Status Indicators</h2>
                <p class="section-subtitle">Every ticket has a clear status that everyone understands</p>
                <div class="status-grid">
                    <article class="status-card">
                        <span class="status-badge status-open">Open</span>
                        <h3>Just Started</h3>
                        <p>New tickets waiting to be addressed</p>
                    </article>
                    <article class="status-card">
                        <span class="status-badge status-in_progress">In Progress</span>
                        <h3>Being Worked On</h3>
                        <p>Active tickets in development</p>
                    </article>
                    <article class="status-card">
                        <span class="status-badge status-closed">Closed</span>
                        <h3>All Done</h3>
                        <p>Completed and resolved tickets</p>
                    </article>
                </div>
            </div>
        </section>
    </main>
    
    <!-- Footer -->
    <footer class="footer">
      <div class="container">
        <p>&copy; 2025 TicketFlow. Built with passion.</p>
      </div>
    </footer>
  </div>
</template>

<!-- Note: Your global CSS will handle all the styling. No <style> block needed here unless you use scoped styles. -->
