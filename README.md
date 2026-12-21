# 📰 Daily News Bot - 48+ Commits Daily

**Last Update:** 2026-12-21 05:12:08

**Total News:** 12

**Sources:** Al Jazeera, NASA, Hacker News, BBC

---

## 📰 Latest News

### 1. Anthropic's developer backlash has officially broken a GitHub record

**Source:** Hacker News

**Category:** technology

**Description:**
<p>Article URL: <a href="https://twitter.com/hanoverr56/status/2134663585133412667">https://twitter.com/hanoverr56/status/2134663585133412667</a></p>
<p>Comments URL: <a href="https://news.ycombinator.com/item?id=50983734">https://news.ycombinator.com/item?id=50983734</a></p>
<p>Points: 55</p>
<p># Comments: 18</p>

🔗 **Read more:** [https://twitter.com/hanoverr56/status/2134663585133412667](https://twitter.com/hanoverr56/status/2134663585133412667)

---

### 2. Undocumented credits Easter egg in Windows NT 4.0's AVI driver (mciavi32.dll)

**Source:** Hacker News

**Category:** technology

**Description:**
<p>Windows NT 4.0's AVI playback driver, mciavi32.dll (the Video for Windows MCI driver that powers mplay32.exe and basically anything else that plays AVI through MCI), has a hidden credits screen. I couldn't find this documented on standard Easter egg indexes.<p>See it in action (GIF): https://i.imgur.com/lMyhlc7.gif<p>To trigger it, play an AVI file in MCI's default playback window (e.g., mplay32.exe, File>Open>[Whatever file, WINNT\clock.avi will suffice]). Then, left-click the viewport 8 times, grouped 2-4-2:<p>click click ... click click click click ... click click<p>Clicks within a group must be under 300ms apart, and the two pauses must be between 500ms and 1500ms. This spells out "AVI" (.- ...- ..) in morse code. Only the gaps are timed, so the dots and dashes don't matter.<p>The video stops, then the credits scroll up over a black background with rainbow-coloured text.<p>Tested on Windows NT 4.0 Build 1381, service pack 6.<p>mciavi32.dll 4.00, linked 1999-02-23, 90,896 bytes
SHA-256 92f7c51a42b9c5b2dd478de6737c3d6093e96f4cec33653df50a629732c2c1c1
Resource MMSCR/MMS is 1,100 bytes in the build I have
Arrays are at file offsets 0x108C0 / 0x108E0
Click check is at file offset 0xCB1E (VA 0x7641CB1E)<p>To test this on your own copy:<p>1. Locate the DLL. On an installed system, it's %SystemRoot%\system32\MCIAVI32.DLL. On the install CD, it's compressed as \I386\MCIAVI32.DL_ (use command "expand MCIAVI32.DL_ mciavi32.dll" to decompress).<p>2. Check the resource (no disassembler needed). The credits sit in a custom resource of type "MMSCR", name "MMS", XOR-encrypted with a running key, 0x80 | (i & 0x7f). With Python and pefile (pip install pefile):<p><pre><code>   python -c "import pefile,sys;p=pefile.PE(sys.argv[1]);t=[e for e in p.DIRECTORY_ENTRY_RESOURCE.entries if str(e.name)=='MMSCR'][0];l=t.directory.entries[0].directory.entries[0].data.struct;d=p.get_data(l.OffsetToData,l.Size);print(bytes(b^(128|i&127) for i,b in enumerate(d)).split(b'@')[0].decode('latin1'))" MCIAVI32.DLL

   If you don't have the pefile, extract it with a tool like Resource Hacker as MMS.bin instead and run:

   python -c "import sys;print(bytes(b^(128|i&127) for i,b in enumerate(open(sys.argv[1],'rb').read())).split(b'@')[0].decode('latin1'))" MMS.bin
</code></pre>
3. The click gaps are defined in two arrays of seven DWORDs in .data. 300,1500,300,300,300,1500,300 (upper) and 0,500,0,0,0,500,0 (lower). The WM_LBUTTONDOWN case of the playback window's procedure calls timeGetTime, checks the gap against both arrays, counts to 7, stops playback, and calls the routine that loads L"MMSCR".<p>If anyone has seen this before, let me know in the comments.</p>
<hr />
<p>Comments URL: <a href="https://news.ycombinator.com/item?id=50983558">https://news.ycombinator.com/item?id=50983558</a></p>
<p>Points: 28</p>
<p># Comments: 0</p>

🔗 **Read more:** [https://news.ycombinator.com/item?id=50983558](https://news.ycombinator.com/item?id=50983558)

---

### 3. Japan's smartphone act at one year: app fees fall, 4% switched browser or search

**Source:** Hacker News

**Category:** technology

**Description:**
<p>Article URL: <a href="https://tokyobrief.com/articles/japan-smartphone-act-one-year-app-fees-choice-screens">https://tokyobrief.com/articles/japan-smartphone-act-one-year-app-fees-choice-screens</a></p>
<p>Comments URL: <a href="https://news.ycombinator.com/item?id=50983461">https://news.ycombinator.com/item?id=50983461</a></p>
<p>Points: 30</p>
<p># Comments: 8</p>

🔗 **Read more:** [https://tokyobrief.com/articles/japan-smartphone-act-one-year-app-fees-choice-screens](https://tokyobrief.com/articles/japan-smartphone-act-one-year-app-fees-choice-screens)

---

### 4. Fresh strikes on Putin's Crimean Bridge halt rail traffic, Ukraine says

**Source:** BBC

**Category:** world

**Description:**
Services across the bridge have been suspended as officials inspect the structure for damage.

🔗 **Read more:** [https://www.bbc.co.uk/news/articles/cxnvvyqjeldzo?at_medium=RSS&at_campaign=rss](https://www.bbc.co.uk/news/articles/cxnvvyqjeldzo?at_medium=RSS&at_campaign=rss)

---

### 5. Tens of thousands of Hezbollah supporters stage mass protest in central Beirut

**Source:** BBC

**Category:** world

**Description:**
The protest by the armed group's supporters comes amid the worst confrontation with the Lebanese state in almost two decades.

🔗 **Read more:** [https://www.bbc.co.uk/news/articles/cq3dd9xlz8x9o?at_medium=RSS&at_campaign=rss](https://www.bbc.co.uk/news/articles/cq3dd9xlz8x9o?at_medium=RSS&at_campaign=rss)

---

### 6. William drags Christmas tree as family laugh in festive photos

**Source:** BBC

**Category:** world

**Description:**
The photo, one of six taken of the family, shows them preparing to celebrate the upcoming holidays.

🔗 **Read more:** [https://www.bbc.co.uk/news/articles/cwp99rzv8p3ro?at_medium=RSS&at_campaign=rss](https://www.bbc.co.uk/news/articles/cwp99rzv8p3ro?at_medium=RSS&at_campaign=rss)

---

### 7. US Senate confirms more than 100 Trump nominees before GOP loses majority

**Source:** Al Jazeera

**Category:** world

**Description:**
Republican-majority Senate races to fill positions before Democrats take control of Congress in January.

🔗 **Read more:** [https://www.aljazeera.com/news/2026/12/21/us-senate-confirms-more-than-100-trump-nominees-before-gop-loses-majority?traffic_source=rss](https://www.aljazeera.com/news/2026/12/21/us-senate-confirms-more-than-100-trump-nominees-before-gop-loses-majority?traffic_source=rss)

---

### 8. Hezbollah chief Naim Qassem says 10,000 killed by Israel

**Source:** Al Jazeera

**Category:** world

**Description:**
Hezbollah leader Naim Qassem says 10,000 people have been killed and at least 30,000 wounded in less than two years.

🔗 **Read more:** [https://www.aljazeera.com/video/newsfeed/2026/12/21/hezbollah-chief-naim-qassem-says-10000-killed-by-israel?traffic_source=rss](https://www.aljazeera.com/video/newsfeed/2026/12/21/hezbollah-chief-naim-qassem-says-10000-killed-by-israel?traffic_source=rss)

---

### 9. Cyberattack targets Libya’s government websites, disrupts services

**Source:** Al Jazeera

**Category:** world

**Description:**
Technical teams are investigating the cyberattack on Libya&#039;s servers as its origins and full impact remain unclear.

🔗 **Read more:** [https://www.aljazeera.com/news/2026/12/21/cyberattack-targets-libyas-government-websites-disrupts-services?traffic_source=rss](https://www.aljazeera.com/news/2026/12/21/cyberattack-targets-libyas-government-websites-disrupts-services?traffic_source=rss)

---

### 10. Prescribed Fire TPR Texas Point RX, Jefferson, Texas

**Source:** NASA

**Category:** nature

**Description:**
Natural event: Wildfires

🔗 **Read more:** [https://eonet.gsfc.nasa.gov/api/v3/events/EONET_27297](https://eonet.gsfc.nasa.gov/api/v3/events/EONET_27297)

---

### 11. Prescribed Fire TXBRR-HFR-FY26-RX-Austin Bayou, Brazoria, Texas

**Source:** NASA

**Category:** nature

**Description:**
Natural event: Wildfires

🔗 **Read more:** [https://eonet.gsfc.nasa.gov/api/v3/events/EONET_27298](https://eonet.gsfc.nasa.gov/api/v3/events/EONET_27298)

---

### 12. Prescribed Fire BRR Brood Pond RX, Matagorda, Texas

**Source:** NASA

**Category:** nature

**Description:**
Natural event: Wildfires

🔗 **Read more:** [https://eonet.gsfc.nasa.gov/api/v3/events/EONET_27299](https://eonet.gsfc.nasa.gov/api/v3/events/EONET_27299)

---


**Built with ❤️ by GitHub Actions**