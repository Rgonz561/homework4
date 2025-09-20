<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
    transactions: []
    type: Array,
    require: true,
    }
}

const emit = defineEmits(['transactionDeleted'])

const deleteTransaction = (id) => {
    emit('transactionDeleted', id)
}