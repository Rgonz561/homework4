<script setup>

</script>

<template>
    <h3>Add a new Transaction</h3>
    <form id="form" @submit.prevent="onSubmit">
    <div class="form-control">
    <label for="text">Enter Transaction</label>
    <input type="text" id="text" v-model="text" placeholder="Enter Transaction...">
    </div>
    <label for="amount">Enter Transaction Amount</label>
    <input type="text" id="amount" v-model="amount" placeholder="Enter Amount...">
    </div>
   
    </form>
</template>