# React Quiz Arena: Answers

Name: Ronnel Gabriel D. Soletario
GitHub username: ronnelgabrielsoletario-spec

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because React StrictMode runs useEffect twice during development.
P2: B, because the file does not exist, so fetch returns a 404 error.
P3: A, because the action type does not match the reducer, so the game state will not update.
P4: A, because I selected the wrong answer. The selected option should turn red, the correct answer green, and the other options fade.
P5: B, because the Next button is not rendered yet when the click handler tries to focus it.
P6: B, because React runs the effect cleanup when the Timer component unmounts.
P7: B, because two intervals may be running at the same time without proper cleanup.
P8: B, because each custom hook call has its own state even if they use the same localStorage key.
P9: C, because React StrictMode may run rendering and memo calculations twice during development.
P10: B, because the difficulty context value is null, so accessing .difficulty causes an error when the page refreshes.

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
What I saw: The page was blank and the Console showed "Too many re-renders."
Why: I called the function inside onClick, causing it to execute during rendering.
Fix: Changed onClick={giveBonus()} to onClick={giveBonus}.

Bug 2:
What I saw: The name input lost focus after every letter.
Why: NameField was created inside PlayerCard, so React treated it as a new component on every render.
Fix: Moved NameField outside PlayerCard and passed name and setName as props.

Bug 3:
What I saw: Clicking Bonus +5 XP only added 1 XP.
Why: All five updates used the same state snapshot.
Fix: Used a functional updater setXp((x) => x + 1) to get the latest state for each update.

Bug 4:
What I saw: A new badge did not appear immediately after clicking Earn a badge.
Why: I used push(), which mutated the existing array instead of creating a new array.
Fix: Used the spread operator to create a new array when updating badges.

Bug 5:
What I saw: A lone 0 appeared under the buttons before earning a badge.
Why: The expression badges.length && returned 0 when there were no badges, and React rendered it.
Fix: Changed badges.length && to badges.length > 0 && to prevent the 0 from appearing.
