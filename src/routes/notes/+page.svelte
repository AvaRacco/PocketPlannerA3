<script>
    import {onMount} from 'svelte';
    let notes = $state('');
    let storedNotes;

    onMount(() => {
        storedNotes = localStorage.getItem('storedNotes');
        if (storedNotes) {
            notes = storedNotes;  
        }
    })
    function updateNotes() {
        return storedNotes = localStorage.setItem('storedNotes', notes);
    }
</script>

<div class="everythingNotes">

    <h1>Notes</h1>

    <textarea name="notes" id="notes" bind:value={notes} onchange={updateNotes}></textarea>

    <style>
        textarea {
            width: 100%;
            min-height: 500px
        }
    </style>

</div>