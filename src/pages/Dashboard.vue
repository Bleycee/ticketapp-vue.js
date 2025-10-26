<template>
  <div class="dashboard-page">
    <header>
      <nav class="navbar">
        <div class="container">
          <div class="nav-content">
            <router-link to="/dashboard" class="logo">TicketFlow</router-link>
            <div class="nav-buttons">
              <router-link to="/tickets" class="btn-start">View Tickets</router-link>
              <button @click="handleLogout" class="btn-logout">Logout</button>
            </div>
          </div>
        </div>
      </nav>
    </header>

    <main>
      <section class="dashboard-header">
        <div class="container">
          <h1>Dashboard</h1>
          <p>Here's an overview of your ticket status</p>
        </div>
      </section>

      <section class="dashboard-content">
        <div class="container">
          <div class="stats-grid">
            <article class="stat-card">
              <h3>Total Tickets</h3>
              <div class="stat-number">24</div>
            </article>
            <article class="stat-card">
              <h3>Open Tickets</h3>
              <div class="stat-number">8</div>
            </article>
            <article class="stat-card">
              <h3>In Progress</h3>
              <div class="stat-number">12</div>
            </article>
            <article class="stat-card">
              <h3>Resolved</h3>
              <div class="stat-number">4</div>
            </article>
          </div>

          <article class="quick-actions">
            <h2>Quick Actions</h2>
            <p>Jump to ticket management to create, edit, or view tickets</p>
            <router-link to="/tickets" class="btn-action">Go to Ticket Management</router-link>
          </article>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div class="container">
        <p>&copy; 2025 TicketFlow. Built with passion.</p>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'Dashboard',
  mounted() {
    const token = localStorage.getItem('ticketapp_session')
    if (!token) {
      this.$router.push('/login')
    }
  },
  methods: {
    handleLogout() {
      localStorage.removeItem('ticketapp_session')
      this.$router.push('/')
    }
  }
}
</script>

<style scoped>
/* Styles are in global CSS */
</style>