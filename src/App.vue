<script setup>
import { ref } from 'vue'
import EventForm from './components/EventForm.vue'
import EventDisplay from './components/EventDisplay.vue'

const registration = ref(null)

const receiveRegistration = (data) => {
  registration.value = data
}
</script>

<template>
  <div>

    <EventForm
      @event-submitted="receiveRegistration"
    />

    <hr>

    <EventDisplay
      :registration="registration"
    />

  </div>
</template>