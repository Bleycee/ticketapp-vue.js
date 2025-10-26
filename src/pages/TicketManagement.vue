<template>
  <div class="ticket-page">
    <header>
      <nav class="navbar">
        <div class="container">
          <div class="nav-content">
            <router-link to="/dashboard" class="logo">TicketFlow</router-link>
            <div class="nav-buttons">
              <router-link to="/dashboard" class="btn-start">Dashboard</router-link>
              <button @click="handleLogout" class="btn-logout">Logout</button>
            </div>
          </div>
        </div>
      </nav>
    </header>

    <main class="ticket-content">
      <div class="container">
        <div class="ticket-header">
          <h1>Ticket Management</h1>
          <button class="btn-create" @click="openCreateModal">
            + Create New Ticket
          </button>
        </div>

        <div class="tickets-grid">
          <article v-for="ticket in tickets" :key="ticket.id" class="ticket-card">
            <div class="ticket-card-header">
              <div>
                <h3>{{ ticket.title }}</h3>
                <span :class="['status-badge', `status-${ticket.status}`]">
                  {{ getStatusLabel(ticket.status) }}
                </span>
              </div>
            </div>
            <p class="ticket-description">{{ ticket.description }}</p>
            <div class="ticket-actions">
              <button class="btn-edit" @click="openEditModal(ticket)">
                Edit
              </button>
              <button class="btn-delete" @click="openDeleteModal(ticket.id)">
                Delete
              </button>
            </div>
          </article>
        </div>
      </div>
    </main>

    <footer class="footer">
      <div class="container">
        <p>&copy; 2025 TicketFlow. Built with passion.</p>
      </div>
    </footer>

    <!-- Create/Edit Modal -->
    <div v-if="showModal" class="modal-overlay" @click.self="closeModal">
      <div class="modal">
        <h2>{{ currentTicket ? 'Edit Ticket' : 'Create New Ticket' }}</h2>
        <form @submit.prevent="handleSubmit">
          <div class="form-row">
            <div class="form-group">
              <label for="title">Title *</label>
              <input
                type="text"
                id="title"
                v-model="formData.title"
                placeholder="Enter ticket title"
              />
              <div v-if="errors.title" class="error-message show">{{ errors.title }}</div>
            </div>
            <div class="form-group">
              <label for="status">Status *</label>
              <select id="status" v-model="formData.status">
                <option value="">Select status</option>
                <option value="open">Open</option>
                <option value="in_progress">In Progress</option>
                <option value="closed">Closed</option>
              </select>
              <div v-if="errors.status" class="error-message show">{{ errors.status }}</div>
            </div>
          </div>

          <div class="form-group">
            <label for="description">Description</label>
            <textarea
              id="description"
              v-model="formData.description"
              placeholder="Describe the ticket..."
            ></textarea>
          </div>

          <div class="form-group">
            <label for="priority">Priority</label>
            <select id="priority" v-model="formData.priority">
              <option value="">Select priority</option>
              <option value="low">Low</option>
              <option value="medium">Medium</option>
              <option value="high">High</option>
            </select>
          </div>

          <div class="modal-actions">
            <button type="button" class="btn-cancel" @click="closeModal">
              Cancel
            </button>
            <button type="submit" class="btn-save">Save Ticket</button>
          </div>
        </form>
      </div>
    </div>

    <!-- Delete Confirmation Modal -->
    <div v-if="showDeleteModal" class="modal-overlay" @click.self="closeDeleteModal">
      <div class="modal delete-modal">
        <h2 class="delete-title">⚠️ Delete Ticket?</h2>
        <p class="delete-description">
          Are you sure you want to delete this ticket? This action cannot be undone.
        </p>
        <div class="ticket-preview">
          <strong>{{ getTicketTitle(deleteTicketId) }}</strong>
        </div>
        <div class="modal-actions">
          <button type="button" class="btn-cancel" @click="closeDeleteModal">
            Cancel
          </button>
          <button type="button" class="btn-delete-confirm" @click="confirmDelete">
            Yes, Delete
          </button>
        </div>
      </div>
    </div>

    <!-- Toast Notification -->
    <div v-if="toast.show" :class="['toast', 'show', toast.type]">
      {{ toast.message }}
    </div>
  </div>
</template>

<script>
export default {
  name: 'TicketManagement',
  data() {
    return {
      tickets: [
        {
          id: 1,
          title: 'Fix login bug',
          description: 'Users are unable to login with their credentials on mobile devices',
          status: 'open',
          priority: 'high'
        },
        {
          id: 2,
          title: 'Update dashboard UI',
          description: 'Redesign the dashboard to match new brand guidelines',
          status: 'in_progress',
          priority: 'medium'
        },
        {
          id: 3,
          title: 'Add export feature',
          description: 'Allow users to export ticket data to CSV format',
          status: 'closed',
          priority: 'low'
        },
        {
          id: 4,
          title: 'Performance optimization',
          description: 'Improve page load time and reduce API response time',
          status: 'in_progress',
          priority: 'high'
        }
      ],
      showModal: false,
      showDeleteModal: false,
      currentTicket: null,
      deleteTicketId: null,
      formData: {
        title: '',
        description: '',
        status: '',
        priority: ''
      },
      errors: {},
      toast: {
        show: false,
        message: '',
        type: ''
      }
    }
  },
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
    },
    openCreateModal() {
      this.currentTicket = null
      this.formData = { title: '', description: '', status: '', priority: '' }
      this.errors = {}
      this.showModal = true
    },
    openEditModal(ticket) {
      this.currentTicket = ticket
      this.formData = {
        title: ticket.title,
        description: ticket.description,
        status: ticket.status,
        priority: ticket.priority
      }
      this.errors = {}
      this.showModal = true
    },
    closeModal() {
      this.showModal = false
    },
    openDeleteModal(ticketId) {
      this.deleteTicketId = ticketId
      this.showDeleteModal = true
    },
    closeDeleteModal() {
      this.showDeleteModal = false
      this.deleteTicketId = null
    },
    validateForm() {
      const newErrors = {}

      if (!this.formData.title || this.formData.title.trim() === '') {
        newErrors.title = 'Title is required'
      }

      if (!this.formData.status) {
        newErrors.status = 'Status is required'
      } else if (!['open', 'in_progress', 'closed'].includes(this.formData.status)) {
        newErrors.status = 'Status must be: open, in_progress, or closed'
      }

      return newErrors
    },
    handleSubmit() {
      this.errors = this.validateForm()

      if (Object.keys(this.errors).length > 0) {
        return
      }

      if (this.currentTicket) {
        // Update existing ticket
        const index = this.tickets.findIndex(t => t.id === this.currentTicket.id)
        if (index !== -1) {
          this.tickets[index] = { ...this.tickets[index], ...this.formData }
        }
        this.showToast('Ticket updated successfully!', 'success')
      } else {
        // Create new ticket
        const newTicket = {
          id: Date.now(),
          ...this.formData
        }
        this.tickets.push(newTicket)
        this.showToast('Ticket created successfully!', 'success')
      }

      this.closeModal()
    },
    confirmDelete() {
      this.tickets = this.tickets.filter(ticket => ticket.id !== this.deleteTicketId)
      this.showToast('Ticket deleted successfully!', 'success')
      this.closeDeleteModal()
    },
    showToast(message, type) {
      this.toast = { show: true, message, type }
      setTimeout(() => {
        this.toast = { show: false, message: '', type: '' }
      }, 3000)
    },
    getStatusLabel(status) {
      if (status === 'in_progress') return 'In Progress'
      return status.charAt(0).toUpperCase() + status.slice(1)
    },
    getTicketTitle(ticketId) {
      const ticket = this.tickets.find(t => t.id === ticketId)
      return ticket ? ticket.title : ''
    }
  }
}
</script>

<style scoped>
/* Styles are in global CSS */
</style>