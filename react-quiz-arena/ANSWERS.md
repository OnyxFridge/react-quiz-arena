# React Quiz Arena: Answers

Name: Enad, Vinz Johan C.
GitHub username: OnyxFridge

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because React Strict Mode in development runs every effect one extra time, so questions.json is requested twice.
P2:  B, because Vite sends back index.html for a missing file, res.json() throws on the HTML, and the catch block dispatches 'failed', so the page shows "Could not load the questions.
P3: C, because the reducer's default case throws for the unknown type 'strat'. An error during rendering unmounts the app, so the page goes blank and the Console shows the error
P4: A, because the wrong answer scores no points (0 / 120). optionClass makes the clicked option red, the correct one green, and fades the other two.
P5:  B, because when the click handler runs, React hasn't drawn the Next button yet, so nextRef.current is null and .focus() throws an error in the Console.
P6: B, because the status becomes finished, App stops rendering <Timer>, and React runs the effect's cleanup, which calls clearInterval.
P7: B, because Strict Mode runs the effect twice in development. Without a cleanup, the first interval never stops, so two intervals tick and 2 seconds disappear per real second.
P8:  B, because each call to useLocalStorage runs its own useState, so each component has separate state and the other one won't update right away.
P9:  C, because each of the 3 key presses re-renders FinishScreen, and Leaderboard inside it re-sorts every time. Strict Mode renders twice in development, so 3 × 2 = 6 logs.
P10:  B, because Header is outside the provider, so useContext returns the default value null. Destructuring difficulty from null throws and the page goes blank.

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5:
