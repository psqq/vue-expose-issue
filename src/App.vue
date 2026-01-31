<template>
  <div>
    <div>x = {{ x }}</div>
    <div>y = {{ y }}</div>
  </div>
</template>

<script>
// @ts-check
export default {
  name: 'TestComponent',
  expose: ['x'],
  data() {
    return {
      x: 1,
      y: 2
    }
  }
}
</script>
