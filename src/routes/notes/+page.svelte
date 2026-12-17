<script>
    import {onMount} from 'svelte';
    let notes = $state('');
    let storedNotes;
    let notesColour = $state('black');

    //keeping the notes stored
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

    <h2>What colour do you want your pen to be?</h2>
     <div class="radio">

        <div class="btnLabel">
            <input type="radio" name="category" id="black" value="black" bind:group={notesColour}>
            <label for="black">Black</label>
        </div>
        <div class="btnLabel">
            <input type="radio" name="category" id="red" value="red"  bind:group={notesColour}>
            <label for="red">Red</label>
        </div>
        <div class="btnLabel">
            <input type="radio" name="category" id="blue" value="blue" bind:group={notesColour}>
            <label for="blue">Blue</label>
        </div>

    </div>

    <textarea class="{notesColour}" name="notes" id="notes" bind:value={notes} onchange={updateNotes}>

    </textarea>

    <style>
        textarea {
            width: 580px;
            min-height: 500px;
            
            padding-left: 1vw;
            padding-right: 1vw;
            /*padding-top: 2vw;*/
            padding-bottom: 2vw;
            border-radius: 10px;
            font-family: "Caveat", cursive;
            font-size: 1.44rem;
        }

        h2 {
            margin-bottom: 0;
        }
    </style>

</div>