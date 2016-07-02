
# Configuration
Now that we now some settings, let's go and configure the bot!  
To make it easier to configure, I have put all the settings that you need on top!

the settings block looks like this:  

    // BustaBit Settings (These are the settings for the gambling portion, look down for the notifications portion)
    var baseBet = 1; // Set the base bet (in Bits), For a baseBet of 1, we reccommend having atleast 7240 Bits, althou 381 is the minumum (but risky).
    var baseMultiplier = 1.05; // Target multiplier: 1.50 (normal), 1.10 (safe) or 1.05 (uber-safe) recommended, going higher might be risky.
    var maxBalance = 50000; //The bot will stop when your total balance is higher than this value (in bits).
    var dryRun = false; // set this to true wil disable the actual betting. (Do not change unless you know what you are doing)


In order to configure the bot, we need to get the settings right.  
The settings shown, are generally okay, but if you have more Bits at your disposal, I recommend upping the baseBet a little.  
At the time of writing, I am working on a generator to get your config for you!  
A the rule used for the betting is:  
For every time you lose, your previous bet get's multiplied by 19.  
You can see what I mean [here](https://shorty.finlaydag33k.nl/pedqIkdK)  
