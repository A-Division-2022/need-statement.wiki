# NEED STATEMENT
Semi-Automatic cardsheet cutting machine
# PROBLEM STATEMENT
College Zerox center is in need of cardsheet cutting machine which cuts the cardsheet of required size

## 2.1 QUESTIONS AND ANSWERS ## 
|sl.no|Questions|answers|objetive|function|Constraints|
|-----|---------|-------|--------|--------|-----------|
|1|which  type of machine do you need|cardsheet cutting machine|yes|-|-|
|2|what type of machine do you need automatic or semiautomatic|semiautomatic|yes|-|-|
|3|what should be the size of machine|2ft*2ft*2ft|-|-|yes|
|4|what is your budget?|less then 4000rs|-|-|yes|
|5|what should be the thickness of cardsheet |0.05mm to 0.10mm|-|-|yes|
|6|It should be portable or fixed?|portable|yes|-|-|
|7|Do you need any indications when machine is on or off?|yes|-|yes|-|
|8|In what size should the cardsheet be cut?|a2,a4,a6|-|-|yes||
|9|How many cardsheet it should cut per minute|it should cut atleast 2-3 pieces per minute|-|-|yes|
|10|what should be the weight of the machine?|5kg|-|-|yes|
|11|Do you need any sensor?|yes|-|yes|-|
|12|whether it should contain storage?|yes|yes|-|-|
|13|Do you need any indication when cardsheet get cuts?|yes|-|yes|-|
|14|what  all things need to display on the screen before cutting the cardsheet |size of cardsheet and pieces|-|yes|-|
|15|whether it should cut fixed size of cardsheet or manually input through screen|manually input through screen|-|yes|-|
|16|which type of blade you require|sharp and standard|yes|-|-|
|17|How many such machines do you need?|only 1|-|-|yes|
|18|Does it need any sensor to sense the paper|yes|-|yes|-|

## 2.2 BASIC SURVEY AND REQUIREMENTS
 |SL.no |Observations from Surveys| Requirements|
|------|-------------------------|------------|
|1. |card sheet cutting machine|it should be automatic|
|2. | Weight | It should be light in weight|
|3. | Size | It should cover the required area|
|4. | Cost | It should be within budget|
|5. | Design | It should be attractive
## 2.3.1 IDENTIFYING CLIENT'S OBJECTIVE
|SL.no|objective|
|-----|---------|
|1|Semi Automatic card sheet cutting machine|
|2|Standard and sharp blade|
|3|Portable|
|4|Storage |
## 2.3.2 PROBLEM DEFINITION
# VERSION 1
Design a Semi automatic cardsheet cutting machine it should be portable and eco friendly the machine should contain storage for cardsheets.
## 2.4.1 IDENTIFIYING CONSTRAINTS
|SL.no|Constraints|
|-----|-----------|
|1|Budget is less than 4000rs|
|2|the volume of the machine is 2ft×2ft|
|3|Machine should cut A2,A4,A6 size of cardsheets|
|4|Weight of machine is 5kg|
|5|Machine should cut 2 to 3 pieces of cardsheets per minute|
|6|Thickness of cardsheet should be 0.05mm to 0.1mm|
## 2.4.2 PROBLEM DEFINITION 
## VERSION 2
Design a semi automatic cardsheet cutting machine which should be operating safely and it should be portable and eco friendly.the machine should contain storage for cardsheets and it should be in size 2ft-2ft-2ft. it should cut 2 to 3 pieces of cardsheets per minute and budget should be under 4000rs. machine should cut A4 size cardsheets and weight should be nearly 5kg.
## 2.5.1 IDENTIFIYING FUNCTIONS
|SL.no|function|
|-----|--------|
|1|cut the card sheet|
|2| Indicate that process has been started and also after cutting the cardsheet| 
|3| Display the number of cardsheet which is Cut|
|4| It should need sensor to sense the paper|
## 2.5.2 PROBLEM DEFINITION 
## VERSION 3
Design a semi automatic cardsheet cutting machine which should be operating safely and it should be portable and eco friendly. the machine should contain storage for cardsheets and it should be in size 2ft-2ft-2ft. it should cut 2 to 3 pieces of cardsheets per minute and  Machine should indicate when the process has been started and  after cutting the process is completed and it should not cut when the cardsheets are empty in machines.
## 2.6 PROBLEM DEFINITION
Design a semi automatic cardsheet cutting machine which should be operating safely and it should be portable and eco friendly. the machine should contain storage for cardsheets and it should be in size 2ft-2ft-2ft. it should cut 2 to 3 pieces of cardsheets per minute and budget should be under 4000rs and it should cut A4 size cardsheets. Machine should indicate when the process has been started and after cutting the process is completed and it should not cut when the cardsheets are empty in machines and prevents operator injuries while the blade is cutting cardsheet.





# 3. Conceptual Design and Product Architecture

# 3.1 FUNCTIONS FROM USER'S AND DESIGNER'S PERSPECTIVE:
|SL.no|function from user perspective|function from designer's perspective|
|-----|------------------------------|------------------------------------|
|1|card sheet cutting machine|it should be automatic|
|2| |it should be indicate cutting of the card sheet|
|3| |it should be display the number of card sheet cut|
|4| |It should transfer the electricity to run steeper motor and LEDs|
|5| |it should collect cutting Card sheet|

# 3.2 FUNCTION TREE
![IMG_202212359_112716657](https://user-images.githubusercontent.com/119927379/209476536-4b873ff7-f823-46b5-9093-bbca814c2e1a.png)

# 3.3 Morphological chat
<!--StartFragment--><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted);">3.3 morphological chat</h2><table role="table" style="box-sizing: border-box; border-spacing: 0px; border-collapse: collapse; margin-top: 0px; margin-bottom: 0px !important; display: block; width: max-content; max-width: 100%; overflow: auto;"><thead style="box-sizing: border-box;"><tr style="box-sizing: border-box; background-color: var(--color-canvas-default); border-top: 1px solid var(--color-border-muted);"><th style="box-sizing: border-box; padding: 6px 13px; font-weight: var(--base-text-weight-semibold, 600); border: 1px solid var(--color-border-default);">SL.no</th><th style="box-sizing: border-box; padding: 6px 13px; font-weight: var(--base-text-weight-semibold, 600); border: 1px solid var(--color-border-default);">subfunction</th><th style="box-sizing: border-box; padding: 6px 13px; font-weight: var(--base-text-weight-semibold, 600); border: 1px solid var(--color-border-default);">mines1</th><th style="box-sizing: border-box; padding: 6px 13px; font-weight: var(--base-text-weight-semibold, 600); border: 1px solid var(--color-border-default);">mines2</th></tr></thead><tbody style="box-sizing: border-box;"><tr style="box-sizing: border-box; background-color: var(--color-canvas-default); border-top: 1px solid var(--color-border-muted);"><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">1</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">Body</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209460032-1f99509d-cceb-4265-8e58-9305190dc1cf.jpg" alt="Screenshot_2022-12-25-12-19-28-15_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>wood</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209460043-b14d0fd2-81fe-4933-9c79-790a59b4da03.jpg" alt="Screenshot_2022-12-25-12-20-38-47_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>metal</td></tr><tr style="box-sizing: border-box; background-color: var(--color-canvas-subtle); border-top: 1px solid var(--color-border-muted);"><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">2</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">roller</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209460343-e70dfaf4-9265-404a-89b6-f56982b62f88.jpg" alt="Screenshot_2022-12-25-12-36-12-59_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>rod</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209460200-894017a4-f1b9-4ba2-adf2-0b1dbc803f1e.jpg" alt="Screenshot_2022-12-25-12-47-34-98_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>wheel</td></tr><tr style="box-sizing: border-box; background-color: var(--color-canvas-default); border-top: 1px solid var(--color-border-muted);"><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">3</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">indication</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209460508-1552729c-aa74-4be7-8047-22e3d8618228.jpg" alt="Screenshot_2022-12-25-13-06-01-61_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>LED</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209460557-b53b6f13-50ac-4f3d-8361-ac2aab7f0b28.jpg" alt="Screenshot_2022-12-25-13-10-23-61_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>beep sound</td></tr><tr style="box-sizing: border-box; background-color: var(--color-canvas-subtle); border-top: 1px solid var(--color-border-muted);"><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">4</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">energy generation</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209460687-2f83591e-de97-4405-bfd9-7ef7baa89b47.jpg" alt="Screenshot_2022-12-25-13-14-10-94_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>battery</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209460704-ebc8afce-87ef-4f59-bd52-dd07dc2045e1.jpg" alt="Screenshot_2022-12-25-13-16-43-20_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>cells</td></tr><tr style="box-sizing: border-box; background-color: var(--color-canvas-default); border-top: 1px solid var(--color-border-muted);"><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">5</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">motor</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209461061-d9d310d7-ae10-4d03-b0bc-9cb1b94e5501.jpg" alt="Screenshot_2022-12-25-13-19-50-43_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>AC motor</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209460774-cc86da01-53d5-428d-ad96-8c9effdaab68.jpg" alt="Screenshot_2022-12-25-13-20-18-38_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>DC motor</td></tr><tr style="box-sizing: border-box; background-color: var(--color-canvas-subtle); border-top: 1px solid var(--color-border-muted);"><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">6</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">transfer the energy</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209461212-619e882d-951b-4fd4-b627-a92e9aee025b.jpg" alt="Screenshot_2022-12-25-13-41-58-70_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>belt</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209461221-f1b59bde-0e62-471e-b772-f95e281f8204.jpg" alt="Screenshot_2022-12-25-13-42-32-70_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>gear</td></tr><tr style="box-sizing: border-box; background-color: var(--color-canvas-default); border-top: 1px solid var(--color-border-muted);"><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">7</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">transfer of electricity</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209461287-514b3658-c011-48ee-b196-d8792c050463.jpg" alt="Screenshot_2022-12-25-13-45-40-87_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>wires</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"></td></tr><tr style="box-sizing: border-box; background-color: var(--color-canvas-subtle); border-top: 1px solid var(--color-border-muted);"><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">8</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);">blade</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"><img src="https://user-images.githubusercontent.com/120019158/209462621-3b97b4ad-a417-466b-a7f1-69ad3ee32120.jpg" alt="Screenshot_2022-12-25-14-43-55-38_40deb401b9ffe8e1df2f1cc5ba480b12" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>cuter</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default);"></td></tr><tr style="box-sizing: border-box; background-color: var(--color-canvas-default); border-top: 1px solid var(--color-border-muted);"><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default); color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">9</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default); color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">display</td><td style="box-sizing: border-box; padding: 6px 13px; border: 1px solid var(--color-border-default); color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><img src="https://user-images.githubusercontent.com/120019158/209463428-cc96621d-5e90-42c1-bf09-96c3a977d25f.jpg" alt="IMG_20221225_151802" style="box-sizing: content-box; border-style: none; max-width: 100%; background-color: transparent;"><span> </span>display</td><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>





