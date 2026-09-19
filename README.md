↓ READ EVERYTHING ↓
MODIFYING IN-GAME FILES IS AGAINST GROWTOPIA RULES!
It is impossible for the server to detect you have modified files, especially rcss and rml. This is like a Minecraft texture pack.

The console.rml and console.rcss files configure what the chat window in Growtopia looks like. These are modified to look almost identical to old chat UI.

Please read all the steps for best experience, you dont need to do everything but read all please.
1. Replace your current console configs in Growtopia\GameData\UI\Windows\Console with these for old chat UI.
2. Open the game, join a world and move the chat so it looks good for you.
3. If you want, open console.rcss and change #move_handle{} (almost on the top of code) min/max-width/height from 27dp to 0dp to remove move hande.
4. Your chat resize handle might look too big or too small compared to your inventory handle, this depends on your screen size. You can change it by changing .resize_hande{} width and height (almost very bottom of the code). 
5. If you also want to have your chat be able to open more or less, you can change .chat_region{} min/max-width/height (very top of code). 90vw means 90% of screen and 740dp means 740 pixels. You can change vw to dp or dp to vw, but not necessary. Note that since the top chat input bar was moved to bottom, min-height has to be more than 0dp (about 31dp) to look like as if it closes to the screen edge. Min- and max-width has to be the same so your chat only opens down and up, not sideways.

There is a good thing about this chat, it is much much better than the new Ubisoft's chat UI. Downside is though that now your mouse scroll is inverted because growtopia messed up their chat. This can't be changed.
Also don't worry about stuff like getting hacked or banned. It is impossible to hack your account from .rml and .rcss files. MODIFYING IN-GAME FILES IS AGAINST GROWTOPIA RULES, but this is so much better than the new chat UI. Modified chat files are impossible to detect, it is like having a texture pack in Minecraft.

If you are a Growtopia staff, I do not use these chat settings. This is a study project for my game engineering studies, to modify a game. I chose to try to modify Growtopia's chat UI, and because this came out so awesome I decided to publish this, and also because I have to add this to github as a submission. I do not promote this anywhere, not in-game and not outside of the game. I hope you understand me.