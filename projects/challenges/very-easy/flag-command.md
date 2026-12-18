# Flag Command — Hack The Box Writeup

## Objective
_Embark on the "Dimensional Escape Quest" where you wake up in a mysterious forest maze that's not quite of this world. Navigate singing squirrels, mischievous nymphs, and grumpy wizards in a whimsical labyrinth that may lead to otherworldly surprises. Will you conquer the enchanted maze or find yourself lost in a different dimension of magical challenges? The journey unfolds in this mystical escape!_
<br>
This write-up solves [Flag Command](https://app.hackthebox.com/challenges/Flag%2520Command) from Hack the Box.

## Tools
* `Google Chrome` (DevTools)

## Procedure
1. **Initial reconnaissance (playing the game):**
   First, I tried to get the flag by playing through the game normally.

   ![Initial game interface](../../assets/images/challenges/1-FlagCommand.PNG)

   ![Game over screen after testing options](../../assets/images/challenges/2-FlagCommand.PNG)

2. **Inspecting the source code:**
   After exhausting the standard paths, I realized the challenge could not be solved by brute-forcing the game options, so I opened Chrome DevTools to inspect the source code.

3. **Analyzing `main.js` and `CheckMessage()`:**
   Inside `main.js`, I found the `CheckMessage()` function and focused on the following logic:

   ```javascript
   if (availableOptions[currentStep].includes(currentCommand) || availableOptions['secret'].includes(currentCommand)) {
       await fetch('/api/monitor', {
           method: 'POST',
           headers: {
               'Content-Type': 'application/json'
           },
           body: JSON.stringify({ 'command': currentCommand })
       })
           .then((res) => res.json())
           .then(async (data) => {
               console.log(data);
               await displayLineInTerminal({ text: data.message });

               if (data.message.includes('Game over')) {
                   playerLost();
                   fetchingResponse = false;
                   return;
               }

               if (data.message.includes('HTB{')) {
                   playerWon();
                   fetchingResponse = false;
                   return;
               }
           });
   }
   ```
   Notice that besides `availableOptions[currentStep]`, the condition also validates commands against `availableOptions['secret']`.

4. **Intercepting network traffic:**
   I went to the **Network** tab and reloaded the page to see where `availableOptions` was coming from. Looking at the `api/options` request, I found the hidden `secret` array in the JSON response:

   ```json
   "secret": [
       "Blip-blop, in a pickle with a hiccup! Shmiggity-shmack"
   ]
   ```

5. **Debugging with breakpoints:**
   I restarted the game and set a breakpoint inside `CheckMessage()` to verify how the `if` condition evaluated the input.

   ![Restarting the terminal game](../../assets/images/challenges/3-FlagCommand.PNG)

   ![Setting a breakpoint in DevTools](../../assets/images/challenges/4-FlagCommand.PNG)

   ![Inspecting the availableOptions variable](../../assets/images/challenges/5-FlagCommand.PNG)

6. **Submitting the secret command:**
   After confirming how `CheckMessage()` handles the secret phrase, I entered it directly into the game terminal:

   ```text
   Blip-blop, in a pickle with a hiccup! Shmiggity-shmack
   ```

7. **Retrieving the flag:**
   The server validated the command via `/api/monitor` and displayed the flag:

   ![Flag displayed in the terminal](../../assets/images/challenges/6-FlagCommand.PNG)

## Findings
Sensitive information (the flag) was exposed through client-side JavaScript logic and an unauthenticated API endpoint (`/api/options`) that returned the hidden secret command.

## Conclusion
Although this was an introductory challenge, it highlights the importance of thoroughly inspecting client-side JavaScript, network requests, and JSON responses rather than relying solely on the visible user interface.