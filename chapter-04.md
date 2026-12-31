---
title: "初階工程師｜寫程式職涯手冊第 4 章"
description: "《The Coding Career Handbook》第 4 章繁體中文翻譯：找到你的節奏、犯錯、創造價值、累積知識。"
permalink: /chapter-04/
---

# 第 4 章　初階工程師（Junior Developer）

> 譯者註：本文譯自 Shawn「swyx」Wang《The Coding Career Handbook》第 4 章，原文來源：[learninpublic.org](https://learninpublic.org/chapters/careers-junior-dev.html)。作者文字以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授權。本譯文為 Ying-Chieh 與 Muse 協作翻譯的改作（adaptation），非原作者官方譯本；本章譯稿經 ChatGPT、Claude 兩版譯文逐段對照原文後合併整理。章節互引保留章號。

> 首先，歡迎來到你的新生活！多問問題！找一個工作上的夥伴，讓你什麼技術問題都敢放心問。絕對不要讓任何人害你覺得問問題很丟臉——沒有什麼笨問題。盡量問。畫圖。讀程式碼。重新確認你的假設。**深呼吸。** *— [Scott Hanselman](https://twitter.com/shanselman/status/1256499721029316608)*

除非是有毒的職場，不然大部分明知道自己在招初階或入門工程師的雇主，都很清楚自己接下了什麼任務：給你所有需要的訓練和支援，讓你在新工作上做出成績！事實上，有少數（很罕見的）雇主甚至**偏好**雇用初階人員，因為他們沒有先入為主的觀念，[可以塑造成符合公司做事方法的樣子](https://stackoverflow.blog/2019/12/12/why-you-should-be-hiring-more-junior-developers/)。

## 找到你的節奏（Finding Your Groove）

身為初階工程師，你的工作是**培養能力，以及把事情做出來的本事**。比起隨時都有答案，更重要的是你能**問出好問題**。時間久了，你會學到怎麼提出有憑有據、讓雇主信賴的看法。

**現在正是你可以什麼都不懂的時候**。現在問，總比一年後才問好。常常把「我不知道」或「可以再解釋一下你的意思嗎？」掛在嘴邊。別人說「我的門隨時開著」，你就照字面當真。盡情發揮好奇心。[用聰明的方式問問題](http://www.catb.org/esr/faqs/smart-questions.html)。他們**本來就得**教你。事實上，有些資深工程師的考核項目，就包括能不能把事情講得簡單易懂，以及會不會指導初階人員。你回報他們的方式，就是把學到的東西放在心上。

> 更多把「無知」變成「力量」的訣竅，請看**自曝其短（Lampshading）**（[第 34 章](https://learninpublic.org/chapters/tactics-lampshading.html)）！

有一招低調但很有力的求助方式，就是請你的導師和同事跟你[結對寫程式](https://en.wikipedia.org/wiki/Pair_programming)（pair programming）。[一開始可能會覺得有點彆扭](https://twitter.com/jkup/status/1256253109288009735)，但近距離看同事怎麼解決問題，總能學到一些微妙的訣竅和小技巧；他們也能看出你在哪裡犯錯，並且給你比一般程式碼審查（code review）更多的來龍去脈。耳濡目染式的知識傳承（knowledge transfer by osmosis）威力超強，效率也超高。這個做法好處多到有些公司（例如 [Pivotal](https://medium.com/@ryanjjones10/what-is-the-pivotal-process-417fab075f4f)）把它定成政策，**一律**結對寫程式，作為實踐[極限程式設計](https://www.amazon.com/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)（Extreme Programming）的一環。Google 最頂尖的兩位工程師 Jeff Dean 和 Sanjay Ghemawat，從在 DEC 的時期[一路結對](https://www.newyorker.com/magazine/2018/12/10/the-friendship-that-made-google-huge)到做出 MapReduce 和 TensorFlow。你不必做到那種程度，但一般來說，大部分初階工程師跟同事「結對」都會受益無窮，如果你的公司還沒有這種慣例，你應該主動要求安排結對時間。

等你摸熟同事怎麼思考、怎麼做事之後，就可以開始在腦袋裡「模擬」他們。接到任務時，你可以問自己：「`$COWORKER` 會怎麼做？」我在之前某份工作，我們有一套很棒的程式碼審查意見分級制度，但我發現，只要先用同事可能會提出的疑慮[自己審一遍程式碼](https://www.netlify.com/blog/2020/03/05/feedback-ladders-how-we-encode-code-reviews-at-netlify/#one-more-tip-the-ground-floor)，甚至還能縮短程式碼審查的等待時間。如果你的團隊想要更多有效做程式碼審查的點子，[Google 的 Code Review 指南](https://google.github.io/eng-practices/review/)是公開的。隨著經驗增加，**你也應該回頭檢視自己以前的作品**，想想怎麼把註解、文件和程式設計做得更好，讓未來的自己更好讀、更好擴充。

**下功夫練解決問題的能力**，而且要知道，我們每個人都跟現在的你一樣掙扎過。花點時間學會用除錯器（debugger）。當你在全新、沒有文件或文件很爛的程式碼庫（codebase）裡摸索，或是要抓詭異的 bug 時，除錯器非常好用。就算 Stack Overflow 或 GitHub 上的 issue 沒有答案，也不要放棄。有時候解決問題只需要休息一下，或是試著把問題[講給一隻橡皮鴨聽](https://en.wikipedia.org/wiki/Rubber_duck_debugging)（rubber duck）！

**搞懂怎麼幫別人來幫你**。跟你的主管說「我卡住了，但我已經試過 X、Y 和 Z。你有什麼方向可以給我嗎？」遠比說「這超出我的能力了」好得多。在寫 issue 或 bug 回報時，要**幫他們來幫你**：下一個好標題；重要細節寫在最前面；不用等人問，就附上錯誤訊息和環境／套件版本；[提供能重現問題的最小範例](https://stackoverflow.com/help/minimal-reproducible-example)；並說明你試過什麼、原本預期會怎樣。如果一張截圖勝過千言萬語，那錄個 gif 或簡短的解說影片就更能說明一切了。更多內容請看 StackOverflow 的指南「[How do I ask a good question?](https://stackoverflow.com/help/how-to-ask)」。

有少數工程師會掉進**相反的**問題：他們不是缺乏自信，而是自信**過頭**。[達克效應](https://en.wikipedia.org/wiki/Dunning%E2%80%93Kruger_effect)（Dunning-Kruger effect）是真的，記住，你不知道自己不知道什麼。剛進公司時，很容易覺得前人全是白痴、到處都是讓人無法接受的技術債（technical debt），而且理論上你知道怎麼修好一切。[切斯特頓的籬笆](https://fs.blog/2020/03/chestertons-fence/)（Chesterton's Fence）提醒我們：遇到自己不懂的東西時，應該先了解它背後的道理。不要愛上自己的程式碼，也不要愛上自己的解法。你可能讀了《Clean Code》就想把它套用在所有事情上，結果發現[在現實世界裡沒那麼管用](https://overreacted.io/goodbye-clean-code/)。

你得向資深同事學很多東西，但同時也要明白，**他們也可能是錯的**。我曾經有個老闆跟我說「React 是物件導向的，因為它用了 class」，我才發現他對 React 的理解有多差。你需要培養判斷力、理解力和說服人的本事，才能走過這段讓人一頭霧水的初期日子。

## 犯錯（Making Mistakes）

你**一定會**搞砸，而且是搞超大的。問題只是什麼時候，而不是會不會。**沒關係。你會活下來的。**我們都經歷過。

你的工作不是永遠不犯錯。你的前輩和主管的工作，是確保不管你犯了**任何**錯，你和公司都能從中復原。有一位初階軟體工程師**上班第一天就不小心毀掉公司的正式環境資料庫**，CTO 還跟他說會有法律責任。[去讀讀那個故事，還有其他闖過類似大禍的人寫的所有回覆](https://www.reddit.com/r/cscareerquestions/comments/6ez8ag/accidentally_destroyed_production_database_on/)。他們都活下來講給你聽了。

以下是資深工程師犯過的錯，只是其中一部分：

- [Instagram 在上線當天把自己 DDoS 了，因為他們忘了放 favicon](https://twitter.com/kevin/status/1256431142086955009)
- [Pixar 有人對 Toy Story 2 下了 `rm -rf`，刪掉 90% 的電影（等於 2 年、價值 $100m 的心血）](https://twitter.com/swyx/status/1018618475311521793)
- [對某家銀行的正式環境做滲透測試，違反客戶指示，一夜之間假造出 $5M](https://twitter.com/alexstamos/status/1255993897697697793)
- [不小心把 iPhone 從 Apple Online Store 下架](https://twitter.com/taquitos/status/1256054066754367488)
- [在伊波拉疫情期間，真的把整個獅子山共和國踢下網路](https://twitter.com/NYCDubliner/status/1256545814782119936)
- [在教別人怎麼避免誤刪資料庫的時候，不小心把資料庫刪了](https://twitter.com/rdmurphy/status/1256796867632848897)
- [誤發 email 給 15k 名使用者，每分鐘一封，連發 2 小時，然後寄道歉信時又重蹈覆轍](https://twitter.com/hellopablo/status/1255991899766349825)
- [每個人一儲存個人資料，資料反而被刪掉](https://twitter.com/capnfabs/status/1256002755933745152)
- [某個文書處理軟體每存檔 1024 次，就把硬碟格式化一次](https://twitter.com/GeePawHill/status/1256342997643526151)
- [走錯大樓，把一家完全不相干的公司的網路弄掛了](https://twitter.com/AlanJohnstone2/status/1256368555487948801)
- [Steam](https://github.com/valvesoftware/steam-for-linux/issues/3671)、[Windows](https://news.ycombinator.com/item?id=18189139) 和 [iTunes](https://www.wired.com/2001/11/glitch-deletes-itunes-drives/) 刪光了使用者的所有資料。

沒關係。你會活下來的。

> 「犯錯是人之常情；要把事情搞得天翻地覆，得靠電腦。」 - *[Bill Vaughan](https://quoteinvestigator.com/2010/12/07/foul-computer/)*

## 創造價值（Adding Value）

只要基本職責都顧好了，不管什麼事找上門，你都會想要**說好**。如果你貪多嚼不爛，幫你一把，或是在情況不妙時出手介入，是你主管和團隊的責任。同時，你答應下來的事，一定要**做得漂亮**。說到底，你的個人品牌（personal brand）就是你做出來的成果。

做超出舒適圈的事，你可能會覺得怕，但想成長就得練到很會做這種事。對抗冒牌者症候群（impostor syndrome）的方法，就是告訴自己「這就是我在做的事」。

試著當一個**幫人消化工作的人（work sink）**，而不是**製造工作的人（work generator）**。主動問主管和產品負責人（product owner），有什麼事你可以幫他們分擔。你的工作是支援他們：他們有面子，你就有面子。Ryan Holiday 稱之為[畫布策略（Canvas Strategy）](https://www.businessinsider.com/ryan-holiday-the-canvas-strategy-2015-5?IR=T)，Harry Truman 則說得更精闢：「**如果你不在乎功勞算誰的，你能完成的事會多到讓你驚訝**」。當然，如果你覺得自己被利用了，就停手。

如果事情做完了就只是乾等，你看起來會又懶又沒幹勁。拿出主動性，事情永遠做不完。

很多時候，**去做沒人想做的事**，最後會讓你變得不可或缺，因為 A）這件事非做不可，而且 B）沒有別人想做。如果你想出聰明的做法，甚至可以靠它做出一番事業（或開一家新創）！

> 重要提醒：別讓人佔你便宜。可以的話，有策略地挑專案（見**「策略」篇**），做出成績時，要在公司內外**行銷自己（Market Yourself）**。

**測試**就是[最常見的例子](https://twitter.com/JesusMurF/status/1064820162422034432)。事實上，展開新工作有個超棒的方法，就是[自願寫測試](https://twitter.com/swyx/status/1064742523426430976)：

- **測試永遠不夠**。總有更多東西可以測，或是測試可以跑得更快，或是你可以移除、換掉沒用的測試。
- **同事會很感激**。使用者看不到測試，所以這常常是大家偷工減料的地方，但每個人都懂測試的價值。
- **熟悉程式碼庫**。要測程式碼，你得先搞懂該在哪裡測。這是藝術，不是科學：如果你用單元測試（unit tests）鋪滿整個程式碼庫，會得到一大堆很表面的程式碼覆蓋率（code coverage），但只要改到任何小細節就有一大堆東西要重構，同時還重複做了很多框架本身的測試。在 [Michael Pollan 那句名言](https://www.webmd.com/food-recipes/news/20090323/7-rules-for-eating)之後，主流建議是「[寫測試。別寫太多。以整合測試為主。](https://kentcdodds.com/blog/write-tests/)」（integration tests）
- **你弄不壞任何東西**。事實上恰恰相反，測試會讓程式碼**更**耐操！
- **你會學到原本不知道的事**，了解你的產品是怎麼運作的。跟產品互動時，你只看得到像你這樣的使用者看到的東西。看程式碼時，你會看到所有被處理掉的邊界情況（edge cases），還有讓這一切成真的那些又醜又硬湊的程式碼！

在 [Netflix](https://twitter.com/trentmwillis/status/1064921178228158465)、[Ionic](https://twitter.com/jthoms1/status/1065029579826434048)、[PayTM](https://twitter.com/kuldeepkeshwar/status/1064959419295776768) 等公司，都有人靠這招在公司裡漂亮起步，你也應該這麼做。

你的程式碼只有放在公司業務的脈絡裡才有價值。用終端使用者的角度，從頭到尾搞懂產品。不要自己假設，有疑問就問，把事情弄清楚。

**想要什麼就開口**。當你越來越了解公司的策略重點，再加上更清楚自己喜歡什麼、擅長什麼，你就可以在挑專案這件事上開始**從被動轉為主動**。你現在的工作不一定是你最後的職涯方向，而且在公司內部轉換重心，比當求職者容易多了。主動爭取跨部門接觸的機會，了解公司裡其他工程師怎麼工作，並且讓自己站到那些會對公司產生重大影響的關鍵專案的必經之路上。這裡還有一些[其他職涯發展的提問](https://github.com/VGraupera/1on1-questions)，可以在跟主管 1-on-1（一對一面談）時使用。

## 累積知識（Growing Your Knowledge）

找到第一份工作，不代表學習就此結束。以前開了頭卻沒學完的東西，都應該繼續學完！現在經濟上比較穩定了，你有餘裕慢慢把知識的缺口補起來：

- 把技術書籍從頭到尾讀完。在充斥著推文和沒什麼內容的部落格文章的世界裡，書就像嚴肅技術討論的沙漠中一座專業知識的綠洲。小心「教學陷阱（Tutorial Trap）」：教學一個接一個看，永遠看不完。挑幾件重要的事深入鑽研。如果你想補一補電腦科學知識的破洞，可以去找 [The Imposter's Handbook](https://bigmachine.io/products/the-imposters-handbook/)，它從編譯器到 Lambda 演算什麼都講，或是看看 [TeachYourselfCS](https://teachyourselfcs.com/)。
- 讀框架和函式庫的原始碼。拿高手的程式碼跟自己的比較，可以學到很多：找出那些刻意跟一般教學內容不一樣的地方，然後問為什麼會這樣。
- 多學幾種語言和框架。在學習**押注技術（Bet on Technologies）**時，暴露療法（exposure therapy）很有效！（[第 24 章](https://learninpublic.org/chapters/strategy-betting-on-tech.html)）
- 了解你用的所有工具背後的思想脈絡：在它之前有什麼？是什麼催生了它？誰做出來的？那些人現在在做什麼？**了解你的工具（Know Your Tools）**（[第 11 章](https://learninpublic.org/chapters/principles-know-your-tools.html)）。
- 事實上，你該開始**追人，而不是追專案（People over Projects）**。追溯他們的過去和他們的導師。他們現在在忙什麼？**接續他們留下的工作（Pick up what they put down）**（[第 19 章](https://learninpublic.org/chapters/principles-pick-up-what-they-put-down.html)）。
- 繼續做**實用的個人專案（Useful Side Projects）**（[第 37 章](https://learninpublic.org/chapters/tactics-side-projects.html)）。

不要什麼都死背，也不要相信自己能把所有東西都記在腦袋裡。開始整理速查表、repo 和部落格文章，**把你的知識開源（Open Source your Knowledge）**（[第 13 章](https://learninpublic.org/chapters/principles-open-source-your-knowledge.html)）。

只有當你能**把學到的東西教給別人**，才算真的知道自己學會了。在寫和講的過程中，你會發現有些以為自己懂的事其實根本不懂，同時也會把你對某個主題所知的一切，濃縮整理成一份實用的資源，以後隨時可以（而且一定會！）拿出來用。

把所學教給別人的方法：

- **去演講**。在公司、在聚會（meetup）、對你的家人、對你的狗、在自己的 YouTube 頻道上對自己講。我不管你是不是內向的人。我也是。90% 的工程師也是（我不知道真正的數字，反正很多）。你覺得自己有辦法整個職涯都躲掉公開談技術嗎？你覺得這件事**有一天**會自己變簡單嗎？你覺得整天自己悶著會學得比較快嗎？**去演講**。演講逼你把自己押上去，承擔風險（skin in the game）。因此出的糗都只是一時的，事實上它會逼你變得更好。擔心你的演講會很爛？別擔心，一定會！每個人肚子裡都有一定數量的爛演講。早點講掉（反正那時無關緊要），比晚點講（那時你沒得選）好。我就不信你[連續講 10 場爛演講](https://podtail.com/en/podcast/screaming-in-the-cloud/episode-39-give-10-bad-talks-all-in-a-row-and-then/)還不會進步。**去演講。**
- **為業界網站撰稿（Guest Writing for Industry Sites）**。你可以從 Dev.to 這種人人都能發文的社群平台開始，但最終你會想讓作品刊登在有篩選、經過同儕審查的業界網站上。對前端工程師來說，就是像 CSS Tricks、Smashing Magazine 和 A List Apart 這些地方。這些不只是很棒的履歷亮點，寫出一篇高品質文章所下的功夫，對累積知識（進而累積名聲）的效果無可比擬。（在[第 18 章](https://learninpublic.org/chapters/principles-writing.html)看看**靠寫作賺稿費（get paid to write）**的方法！）
- **寫部落格**。寫部落格是不需任何人許可的學習（permissionless learning）的終極形式：你可以用自己的方式、在自己的網域下**邊學邊分享**。如果你想建立品牌或某個領域的專業，就把寫作聚焦在特定主題上，讓大家開始認得你的作品，並訂閱追蹤更新。
- **回答問題**。信不信由你，你其實被自己的興趣和自己會問的問題給限制住了。有些事你甚至不知道自己不知道。想找部落格題材、想學得比單打獨鬥更快，有個辦法就是**回答別人的問題**。在 StackOverflow、Twitter、Reddit 和 GitHub issues 上，有數不完的人在找人幫忙。多練習回答問題，你會越來越會回答（[省下打字的力氣](https://www.hanselman.com/blog/DoTheyDeserveTheGiftOfYourKeystrokes.aspx)！把常見的回答寫成部落格文章！），而且你也會開始**發現自己從來沒想過要問的問題**。這些問題往往會在你日後的工作中出現。「[在網路上熱心助人](https://twitter.com/patio11/status/991746610253086720)」的另一個好處是，那些社群的維護者（maintainer）會注意到你，找你去幫忙。

> 「一人教，兩人學。」 - Robert Heinlein

這一切**邊學邊分享**，也會幫你建立人脈。人脈帶來的好處會隨時間像複利一樣累積（compound），所以不如早點開始。

最後，你要讓自己的面試功力保持敏銳。這**不會**是你的最後一份工作。每年看看外面的機會、去面試一次。當你的備案只是繼續待在現有的工作時，從拓展人脈、挑公司到談條件，你在每件事上都佔上風。
