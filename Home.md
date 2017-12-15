﷽

নবীন পিএইচপি ডেভেলপারদের জন্য সহজ, কম্প্যাক্ট গাইডলাইন [PHP: The Right Way][5] এর ট্রান্সলেশনে যারা কন্ট্রিবিউট করতে আগ্রহী - **স্বাগতম**! 

এই উইকিতে কন্ট্রিবিউটরদের জন্য কিছু সাধারণ নির্দেশনা আছে যা আমাদের একসাথে কাজ করার প্রক্রিয়াকে সহজ করবে। এবং একইসাথে আমাদের অনুবাদের ভাব-প্রকাশভঙ্গির একটি রূপরেখা দেওয়ার চেষ্টা করবে যাতে পাঠকের কাছে বিভিন্নজনের করা বিক্ষিপ্ত অনুবাদের মত মনে না হয় ও বক্তব্যের ধারাবাহিকতা সাবলীল ও সাচ্ছন্দ্যপূর্ন হয়। 

## প্রস্তুতি পর্ব 
* অলরেডি জয়েন না করে থাকলে [Slack ওয়ার্কস্পেস][4] এ জয়েন করুন  
* [অনুবাদ প্রজেক্ট](https://github.com/ajaxray/php-the-right-way) এ গিয়ে তা আপনার অ্যাকাউন্টে [ফর্ক করে নিন][1] 
* ক্লোন করুন ও আপস্ট্রিম সেট করুন 
```bash
git clone https://github.com/<your-username>/php-the-right-way.git
cd php-the-right-way
git checkout gh-pages
# Assign the base repo of Bangla translation to a remote named "upstream"
git remote add upstream https://github.com/ajaxray/php-the-right-way.git
```

## যেভাবে অংশগ্রহণ করবেন 
1. প্রজেক্ট এর [কন্ট্রিবিউশন সম্পর্কিত পেজ][2] একবার দেখে নিন।  
2. অনুবাদ শুরু করার পূর্বে [[বাংলা স্টাইল গাইড|বাংলা-অনুবাদের-স্টাইল-গাইড]] ও [[সতর্কতা|কিছু-জরুরি-সতর্কতা]] দেখে নিন।
3. [প্রাথমিক অনুবাদ][3] প্রজেক্টের `To Do` কলামে থাকা যে ইস্যুটি নিয়ে কাজ করতে চান তা নিজের নামে অ্যাসাইন করে নিন ও কার্ডটি `In Progress` কলামে মুভ করুন।   
4. লোকাল কপি আপডেট করে নিন
```bash
git checkout gh-pages
git pull upstream gh-pages
```
5. আপডেটেড `gh-pages` ব্রাঞ্চ থেকে আপনার ইস্যুর জন্য (সংক্ষিপ্ত ও অর্থবোধক নামে) একটি টপিক ব্রাঞ্চ তৈরি করুন 
```bash
git checkout -b <topic-branch-name>
```
6. ইস্যু ডেসক্রিপশনে _Files to update_ সেকশনে নির্দেশিত ফাইলগুলো অনুবাদ করুন।
7. প্রত্যেক সেকশন অনুবাদ হয়ে গেলেই কমিট করুন। কমিট মেসেজে সেকশনের ইংরেজি নাম উল্লেখ করুন। 
8. একটা ইস্যুর নির্দেশিত অংশের অনুবাদ সম্পুর্ণ হয়ে (গেলে কমিট করার পর) - 
    1. লোকাল কপি আপডেট করুন `git pull --rebase upstream gh-pages`
    2. নিজের রিপোতে পুশ করুন `git push origin <topic-branch-name>` 
    3. [Pull Request তৈরি করুন][6]
    4. প্রজেক্টে কার্ডটি `In Review` কলামে মুভ করুন। 
9. Pull Request এ যেকোনো সাজেশন/কমেন্টে (যদি করা হয়) দ্রুত রেসপন্স করুন ও প্রয়োজনে কমিট+পুশ করে PR আপডেট করুন।  
10. Pull Request একসেপ্ট হয়ে গেলে 3 নং থেকে স্টেপগুলো রিপিট করুন। 

সবগুলো ইস্যুতে নির্দেশিত ফাইলের সংখ্যা ও কন্টেন্টের পরিমাণ সমান নয়। কোন ইস্যু নিয়ে কাজ শুরু করার পর কন্টেন্ট অনেক বেশি মনে হলে কিছু অংশ সারিয়ে নিয়ে আরেকটি ইস্যু তৈরি করা যেতে পারে কিনা - এ বিষয়ে Slack এ প্রস্তাব রাখতে পারেন।

যদি কোন কারণে টাস্ক নেয়ার পর শেষ/কন্টিনিউ করতে না পারেন তাহলে কার্ডটি আবার `To Do` কলামে সরিয়ে রাখুন ও আমার নামে (ajaxray) অ্যাসাইন করে দিন। কিছু কাজ হয়ে গিয়ে থাকলে তা আপনার রিপোতে পুশ করে আমাকে/Slack এ জানিয়ে রাখুন যাতে যিনি পরবর্তিতে ওই ইস্যুতে কাজ করবেন তিনি সেখান থেকে সাহায্য নিতে পারেন।  

[1]: https://guides.github.com/activities/forking/
[2]: https://github.com/ajaxray/php-the-right-way/blob/gh-pages/CONTRIBUTING.md
[3]: https://github.com/ajaxray/php-the-right-way/projects/1
[4]: https://join.slack.com/t/phptherightway-bn/shared_invite/enQtMjc4MjQ1MjAwODcwLTExMGM3MmM3OTcwMjBkMzZmNzNjZDNlY2EzZTM2ODhiMGZiNzZkNGE3ZWU0ZWFkZmUwZjdkMjZiNWM1YzNiNjE
[5]: http://www.phptherightway.com/
[6]: https://help.github.com/articles/using-pull-requests/