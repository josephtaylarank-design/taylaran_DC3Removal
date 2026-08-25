<script setup>
import { ref } from 'vue'

const participantName = ref('')
const studentId = ref('')
const event = ref('')
const attendanceType = ref('')
const email = ref('')

const emit = defineEmits(['event-submitted'])

const submitForm = () => {
  emit('event-submitted', {
    participantName: participantName.value,
    studentId: studentId.value,
    event: event.value,
    attendanceType: attendanceType.value,
    email: email.value
  })
}
</script>

<template>
  <div>
    <h2>Event Registration</h2>

    <form @submit.prevent="submitForm">

      <!-- Participant Name -->
      <label>Participant Name:</label>
      <input
        type="text"
        v-model="participantName"
        required
      >

      <br><br>

      <!-- Student ID -->
      <label>Student ID:</label>
      <input
        type="text"
        v-model="studentId"
        required
      >

      <br><br>

      <!-- Event -->
      <label>Event:</label>
      <select v-model="event" required>
        <option value="">Select an Event</option>
        <option value="IT Week">IT Week</option>
        <option value="Technology Summit">Technology Summit</option>
        <option value="Student Leadership Seminar">
          Student Leadership Seminar
        </option>
      </select>

      <br><br>

      <!-- Attendance Type -->
      <label>Attendance Type:</label>

      <input
        type="radio"
        value="On-site"
        v-model="attendanceType"
        required
      >
      <span>On-site</span>

      <input
        type="radio"
        value="Online"
        v-model="attendanceType"
      >
      <span>Online</span>

      <br><br>

      <!-- Email -->
      <label>Email:</label>
      <input
        type="email"
        v-model="email"
        required
      >

      <br><br>

      <!-- Submit Button -->
      <button type="submit">
        Register for Event
      </button>

    </form>
  </div>
</template>