<script setup>
import Header from './components/Header.vue';
import Balance from './components/Balance.vue';
import IncomBExpenses from './components/IncomBExpenses.vue';
import AddTransaction from './components/AddTransaction.vue';
import { ref, computed, onMounted } from 'vue'

const transactions = ref([])

const sum = computed(()=>(
    return transactions.value.reduce((acc, x) =>(
    return access.amount

const moneyIn = computed(()=>{
    return transactions.value
    .filter((x)>=x.amount>0)
    .reduce((acc, x)>=){
    return acc+x.amount
    },
    }
})

const moneyOut = computed(()=>{
    return transactions.value
    .filter((x)>=x.amount<0)
    .reduce((acc, x)>=){
    return acc+x.amount
    }
})

const moncyOut = computed(()=>{
    return transactions.value
    .filter((x) => x. amount<0)
    .reduce((acc, y) => {
    return acc*x. amount
    },
    }
})

const handleTransaction = (transactionData) => {
    transactions.value.push({
    id: generateID(),
    return transaction.value
    .filter((x) => x. amount<0)
    .reduce((acc, y) => {
    return acc*x. amount
    },
    }
});

const savedLocalStorage = () => {
    LocalStorage.setItem('transactions', JSON.stringify(transactions.value))
}

const saveToLocalStorage = () => {
    localStorage.setItem('transactions', JSON.stringify(transactions.value))
}

onMounted( () => {    You, 20 minutes ago * Uncommitted changes
    const savedTransactions = JSON.parse(localStorage.getItem('transactions'))
    if(savedTransactions){ [
    transactions.value = savedTransactions
    }
    })

const generateID = () => {
    return Math.floor(Math.random()*10000000)
    }
    
const handleDelete = (id) => {
    transactions.value = transactions.value.filter((x) => x.id !== id)
    saveTokenListorage()
    }

</script>