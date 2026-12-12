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
            width: 95%;
            min-height: 500px;
            background-color: white;
            padding-left: 1vw;
            padding-right: 1vw;
            padding-top: 2vw;
            padding-bottom: 2vw;
            border-radius: 10px;
        }
    </style>

</div>