<template>
  <div class="dashboard-container">
    <h2>👔 Administrator Dashboard</h2>
    
    <!-- No applicants message -->
    <div v-if="applicants.length === 0" class="no-data">
      <p>📭 No applicants yet. Switch to Applicant Form to add applications.</p>
    </div>

    <!-- Table view for applicants -->
    <div v-else class="table-wrapper">
      <table class="applicants-table">
        <thead>
          <tr>
            <th>#</th>
            <th>First Name</th>
            <th>Surname</th>
            <th>Date of Birth</th>
            <th>Address</th>
            <th>Phone</th>
            <th>Gender</th>
            <th>National ID</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(applicant, index) in applicants" :key="index">
            <td>{{ index + 1 }}</td>
            <td>{{ applicant.firstname }}</td>
            <td>{{ applicant.surname }}</td>
            <td>{{ formatDate(applicant.dob) }}</td>
            <td>{{ applicant.address }}</td>
            <td>{{ applicant.phone }}</td>
            <td>{{ applicant.gender }}</td>
            <td>{{ applicant.nationalId }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Statistics -->
    <div v-if="applicants.length > 0" class="stats">
      <p>📊 Total Applications: <strong>{{ applicants.length }}</strong></p>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  applicants: {
    type: Array,
    default: () => []
  }
})

// Format date to readable format
const formatDate = (dateString) => {
  if (!dateString) return 'N/A'
  const date = new Date(dateString)
  return date.toLocaleDateString('en-GB')
}
</script>

<style scoped>
.dashboard-container {
  padding: 20px;
  background: #f9f9f9;
  border-radius: 10px;
}

h2 {
  text-align: center;
  color: #2d10ad;
  margin-bottom: 20px;
}

.no-data {
  text-align: center;
  padding: 50px;
  background: white;
  border-radius: 10px;
  color: #666;
}

.no-data p {
  font-size: 16px;
}

.table-wrapper {
  overflow-x: auto;
}

.applicants-table {
  width: 100%;
  border-collapse: collapse;
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.applicants-table th {
  background: #42b983;
  color: white;
  padding: 12px;
  text-align: left;
  font-weight: bold;
}

.applicants-table td {
  padding: 10px 12px;
  border-bottom: 1px solid #eee;
}

.applicants-table tr:hover {
  background: #f5f5f5;
}

.stats {
  margin-top: 20px;
  padding: 10px;
  background: #e8f5e9;
  border-radius: 5px;
  text-align: center;
}

.stats p {
  margin: 0;
  color: #2e7d32;
}
</style>