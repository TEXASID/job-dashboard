<template>
  <div class="form-container">
    <h2>📝 Applicant Form</h2>
    
    <!-- Success Message -->
    <div v-if="showSuccess" class="success-message">
      ✅ Application submitted successfully!
    </div>

    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label>First Name *</label>
        <input 
          type="text" 
          v-model="formData.firstname"
          required
          placeholder="Enter first name"
        >
      </div>

      <div class="form-group">
        <label>Surname *</label>
        <input 
          type="text" 
          v-model="formData.surname"
          required
          placeholder="Enter surname"
        >
      </div>

      <div class="form-group">
        <label>Date of Birth *</label>
        <input 
          type="date" 
          v-model="formData.dob"
          required
        >
      </div>

      <div class="form-group">
        <label>Address *</label>
        <textarea 
          v-model="formData.address"
          required
          rows="3"
          placeholder="Enter your full address"
        ></textarea>
      </div>

      <div class="form-group">
        <label>Phone Number *</label>
        <input 
          type="tel" 
          v-model="formData.phone"
          required
          placeholder="+250 78X XXX XXX"
        >
      </div>

      <div class="form-group">
        <label>Gender *</label>
        <div class="radio-group">
          <label>
            <input type="radio" value="Male" v-model="formData.gender"> Male
          </label>
          <label>
            <input type="radio" value="Female" v-model="formData.gender"> Female
          </label>
          <label>
            <input type="radio" value="Other" v-model="formData.gender"> Other
          </label>
        </div>
      </div>

      <div class="form-group">
        <label>National ID *</label>
        <input 
          type="text" 
          v-model="formData.nationalId"
          required
          placeholder="Enter National ID number"
        >
      </div>

      <button type="submit" class="submit-btn">Submit Application</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Emit event to parent component
const emit = defineEmits(['submit-application'])

// Form data
const formData = ref({
  firstname: '',
  surname: '',
  dob: '',
  address: '',
  phone: '',
  gender: '',
  nationalId: ''
})

// Success message state
const showSuccess = ref(false)

// Handle form submission
const handleSubmit = () => {
  // Emit the data to parent
  emit('submit-application', { ...formData.value })
  
  // Show success message
  showSuccess.value = true
  
  // Clear form
  formData.value = {
    firstname: '',
    surname: '',
    dob: '',
    address: '',
    phone: '',
    gender: '',
    nationalId: ''
  }
  
  // Hide success message after 3 seconds
  setTimeout(() => {
    showSuccess.value = false
  }, 3000)
}
</script>

<style scoped>
.form-container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  background: #f9f9f9;
  border-radius: 10px;
}

h2 {
  text-align: center;
  color: #e7d90f;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #555;
}

input, textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 14px;
}

input:focus, textarea:focus {
  outline: none;
  border-color: #42b983;
}

.radio-group {
  display: flex;
  gap: 20px;
  margin-top: 5px;
}

.radio-group label {
  display: flex;
  align-items: center;
  gap: 5px;
  font-weight: normal;
  cursor: pointer;
}

.submit-btn {
  width: 100%;
  padding: 12px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 16px;
  cursor: pointer;
  margin-top: 10px;
}

.submit-btn:hover {
  background: #09e740;
}

.success-message {
  background: #d4edda;
  color: #155724;
  padding: 10px;
  border-radius: 5px;
  margin-bottom: 20px;
  text-align: center;
  border: 1px solid #c3e6cb;
}
</style>