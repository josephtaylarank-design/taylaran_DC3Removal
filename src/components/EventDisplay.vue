<script setup>
defineProps({
  registration: Object
})
</script>

<template>
  <div v-if="registration">

    <h2>Event Registration</h2>

    <p>
      <strong>Participant Name:</strong>
      {{ registration.participantName }}
    </p>

    <p>
      <strong>Student ID:</strong>
      {{ registration.studentId }}
    </p>

    <p>
      <strong>Event:</strong>
      {{ registration.event }}
    </p>

    <p>
      <strong>Attendance Type:</strong>
      {{ registration.attendanceType }}
    </p>

    <p>
      <strong>Email:</strong>
      {{ registration.email }}
    </p>

  </div>
</template>

