<template>
  <div class="auth-page">
    <header>
      <nav class="navbar">
        <div class="container">
          <div class="nav-content">
            <router-link to="/" class="logo">TicketFlow</router-link>
            <div class="nav-buttons">
              <router-link to="/signup" class="btn-start">Get Started</router-link>
            </div>
          </div>
        </div>
      </nav>
    </header>

    <main class="auth-container">
      <div class="container">
        <article class="auth-box">
          <h2>Welcome Back</h2>
          <p>Login to access your tickets</p>
          
          <form @submit.prevent="handleSubmit">
            <div class="form-group">
              <label for="email">Email Address</label>
              <input
                type="email"
                id="email"
                v-model="formData.email"
                placeholder="Enter your email"
              />
              <div v-if="errors.email" class="error-message show">{{ errors.email }}</div>
            </div>
            
            <div class="form-group">
              <label for="password">Password</label>
              <input
                type="password"
                id="password"
                v-model="formData.password"
                placeholder="Enter your password"
              />
              <div v-if="errors.password" class="error-message show">{{ errors.password }}</div>
            </div>
            
            <button type="submit" class="submit-btn">Login</button>
          </form>
          
          <p class="auth-link">
            Don't have an account? <router-link to="/signup">Sign up</router-link>
          </p>
        </article>
      </div>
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
  name: 'LoginPage',
  data() {
    return {
      formData: {
        email: '',
        password: ''
      },
      errors: {}
    }
  },
  methods: {
    validateForm() {
      const newErrors = {}
      
      if (!this.formData.email) {
        newErrors.email = 'Email is required'
      } else if (!/\S+@\S+\.com$/.test(this.formData.email)) {
        newErrors.email = 'Please enter a valid email ending in .com'
      }
      
      if (!this.formData.password) {
        newErrors.password = 'Password is required'
      }
      
      return newErrors
    },
    handleSubmit() {
      this.errors = this.validateForm()
      
      if (Object.keys(this.errors).length > 0) {
        return
      }
      
      localStorage.setItem('ticketapp_session', 'fake-token-12345')
      this.$router.push('/dashboard')
    }
  }
}
</script>

<style scoped>
/* Styles are in global CSS */
</style>