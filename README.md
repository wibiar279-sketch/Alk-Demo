# Alkemal Core: clickable demo

**Open it: https://wibiar279-sketch.github.io/Alk-Demo/**

A back office for a food importer: supplier papers, landed cost, stock by batch and date, orders, approvals, proof of delivery, debtors, both sides of every journal entry, and the month-end. It runs in your browser: no account, nothing to install. The guided tour has 17 steps, from a supplier's scan to a closed month.

- All customers, suppliers, products, prices and people are invented. No figure in here is the company's own.
- **AI is simulated until you connect it.** Without a connection the readings are prepared answers, "Ask" follows fixed rules that the page shows you, and nothing you do is sent anywhere.
- **Connected, it is the real Claude.** Under "AI workers", enter a Claude API key of your own. It stays in your browser and goes to Anthropic only: it is not in these files, and other visitors do not get it. Sonnet 5.6 then reads the pages of the sample papers. Haiku 5.5 answers questions, matches product names and drafts reminders. For a question it can look into every table your role may see, and change nothing. What you type and the papers you pick go to Claude, only when you press a button.
- Everybody pays with their own key. Use one with a low monthly limit, and do not tick "Remember it on this device" on a shared computer.
- Two things are loaded from elsewhere when the page opens or a PDF is picked: the text font from Google Fonts, and the PDF reader from cdn.jsdelivr.net. Neither of them gets your papers or what you type.
- **What it checks.** What can never be right is refused, what is possible but unlikely is asked once with a tick and a reason, and where one person alone could lose money or goods a second one has to agree. Early warnings, measures, own reports and a file with all tables for Excel are in it too.
- **What it leaves out** stands on the page *What is not in here*, in the menu under Playground. The most important: no login and no passwords, no server, no mails, no live connection to Excel, no PowerPoint or PDF of a report, no GST return page, no packing steps, no photo with a claim, no comparison of a platform report parcel by parcel. The real system has all of them.
- Changes stay in your browser, and "Clock and reset" puts everything back to the start.

These files are made elsewhere and copied here. Changes made to them in this repository are overwritten.
