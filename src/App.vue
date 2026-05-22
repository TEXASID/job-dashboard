<template>
  <div class="app">
    <h1>💼 Job Application System</h1>
    
    <!-- Tab Navigation -->
    <div class="tabs">
      <button 
        :class="{ active: currentTab === 'form' }" 
        @click="currentTab = 'form'"
      >
        📝 Applicant Form
      </button>
      <button 
        :class="{ active: currentTab === 'admin' }" 
        @click="currentTab = 'admin'"
      >
        👔 Administrator Dashboard
      </button>
    </div>

    <!-- Tab Content -->
    <div class="tab-content">
      <ApplicantForm 
        v-if="currentTab === 'form'"
        @submit-application="addApplication"
      />
      <AdminDashboard 
        v-else-if="currentTab === 'admin'"
        :applicants="applicants"
      />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ApplicantForm from './components/ApplicantForm.vue'
import AdminDashboard from './components/AdminDashboard.vue'

// Current active tab
const currentTab = ref('form')

// Array to store all applications
const applicants = ref([])

// Add new application to the array
const addApplication = (applicationData) => {
  applicants.value.push(applicationData)
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: #75f002;
}

.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

.tabs {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  justify-content: center;
}

.tabs button {
  padding: 12px 24px;
  font-size: 16px;
  cursor: pointer;
  background: white;
  border: 2px solid #42b983;
  border-radius: 8px;
  transition: all 0.3s;
}

.tabs button:hover {
  background: #42b983;
  color: white;
}

.tabs button.active {
  background: #42b983;
  color: white;
}

.tab-content {
  background: white;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
</style>