<!-- 01:04:28 - 23/10
00:30:30 - 23/10
DONE
So... -->
<h1 align="center">Ui Kit processing...</h1>
<p>At this point, I'm a little disapointed about this project. Ui it was... Unsatisfying. I'm not wining, obviously, I'm just descibing remarcable moments of development processes.</p>
<p>So, issues I faced:
<ul>
	<li> 
		<h2>No typography provided</h2>
		<p>This one took me about hour to catch up (I know, it's long, and, probably, not worth it, but I like things to be done properly).</p>
		<p>I mean, I know about Font Fascia in Figma, and I used it. But the only problemes it solves - determing the fonts and singling out a default body font.<br>What this plugin does not solves is the problem of determing styles and sphere of their usage. So, I needed to reprocess all two templates (mobile & desktop). I just wanted to make sure, that no font style were missed</p>
	</li>
	<li> 
		<h2>No units</h2>
		<p>Not really a huuge issue. I've never used it in development anyway. But I <i>wanted</i> to start with this project</p>
	</li>
	<li> 
		<h2>No consistency in buttons</h2>
		<p>Well this one frustrated me. I mean, look, for light desktop version here is 3 styles for buttons, 1 style for 'modal' button (button in modal window)</p>
		<img height="200" src="https://raw.githubusercontent.com/HighSites/HighSites/main/assets/VintalLife/wiki/UiKit/ButtonsDesktop.png">
		<p>Whilst there is there are 6 buttons on the page and 2 in modal windows. And that wouldn't be an issue. I could distribute styles according to purposes. <br> <b>But!</b><br> Here is styles for mobile version:</p>
		<img height="200" src="https://raw.githubusercontent.com/HighSites/HighSites/main/assets/VintalLife/wiki/UiKit/ButtonsMobile.png">
		<p>Buttons behaviour is completely different, if we a re stuck to purposes. And some buttons are missing, while some are new</p>
		<p>So, my decision was to make it my way. I saved two types of buttons: one is colored (any color), it turns pink on hever, and the other is transparent with border</p>
	</li>
</ul></p>
<p>Anyway, there <i>is</i> UiKit, and that a really good start</p>
<p>And, at the end,  here is my thoughts
	<ul>
		<li>
			It's a pity, text does not change it size from mobile to desktop. I really liked to implement this calc expressions and watch it smoothly grow from one screen resolution to another. Such a fun)
		</li>
		<li>
			Not very useful UiKit after all, it hlped with colors only, and gave a hint how elements like cards ang logos should behave 
		</li>
		<li>
			But, anyway, I want to implement color theme switching through css variables only (to reduce nested styles amount and avoid changing classes for every block - this is neccesary if want to use BEM methology). And I'm reealy exited about that :)
		</li>
	</ul>
</p>
<h1 align="center">🎀</h1>