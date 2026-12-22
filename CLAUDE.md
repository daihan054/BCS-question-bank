# General Govt Job Question Bank — conventions

এই repo-টি সাধারণ সরকারি চাকরির (বিসিএস, ব্যাংক, প্রাইমারি, NTRCA, ৯ম–২০তম গ্রেড) বিগত সালের প্রশ্নের একটি সংকলন, IT question bank repo-র আদলে তৈরি।

## MAIN PRINCIPLE (overrides every other rule): MCQ প্রশ্ন ও অপশন কখনো বদলানো হবে না
- প্রশ্নের লাইন, প্রতিটি অপশন লাইন ও `answer:` লাইন হুবহু যেভাবে পরীক্ষায় এসেছে সেভাবেই থাকবে (byte-identical) — বানান/ছাপার ভুল থাকলেও বদলানো হবে না।
- শুধু explanation body (collapsible block-এর ভেতরের অংশ) সম্পাদনাযোগ্য।
- `answer:` লাইন শুধু তখনই বদলানো যাবে যখন রিসার্চে স্পষ্ট হয় প্রদত্ত উত্তর ভুল; তখন explanation-এ পুরনো উত্তর ও কেন ভুল তা লিখতে হবে।

## SOURCE & COPYRIGHT (জরুরি)
- প্রশ্ন + চারটি অপশন + সঠিক উত্তর: আসল পরীক্ষার (BPSC ইত্যাদি) পাবলিক প্রশ্ন ও ফ্যাক্ট — যেকোনো পাবলিক সোর্স (যেমন uttoron.academy) থেকে নেওয়া যায়।
- **Explanation কখনো কোনো সাইট/বই থেকে কপি করা হবে না।** প্রতিটি explanation রিসার্চ করে নিজের ভাষায় লিখতে হবে। অন্যের লেখা ব্যাখ্যা হুবহু তুলে দেওয়া নিষিদ্ধ।

## Rule 1 — formatting (mcq-answers)
```
<!-- TOC START -->
**Table of Contents** — N subtopics · M questions
- [Subtopic (count)](#anchor)
<!-- TOC END -->

---

## Subtopic (count)

1. **প্রশ্ন?** *[exam tag]*  
   (a) অপশন  
   (b) অপশন  
   (c) অপশন  
   (d) অপশন

   answer: c — অপশন টেক্সট  

   <details>
   <summary><b>Explanation</b></summary>
   <blockquote>

   **সঠিক উত্তর: (c) ...।** ...নিজের লেখা বিস্তারিত বাংলা ব্যাখ্যা...

   </blockquote>
   </details>
```

## Rule 2 — explanation
- নিজের জ্ঞানে নয়, ইন্টারনেটে রিসার্চ করে তথ্য যাচাই করে explanation লিখতে হবে।
- gk/math/bangla-type বিষয়ের explanation বাংলায়; বিশ্ববিদ্যালয় ১ম বর্ষের শিক্ষার্থীও যেন সহজে বোঝে।

## Rule 3 — exam tag
- প্রতিটি প্রশ্নের পাশে exam tag বসবে italic bracket-এ, যেমন: `*[50th BCS 2026-01-30]*`, `*[Combined Bank Officer 2024-10-04]*`।
- একই প্রশ্ন একাধিক পরীক্ষায় এলে একাধিক tag: `*[50th BCS 2026-01-30], [45th BCS 2023-05-19]*`।

## Rule 4 — count & sorting
- প্রতিটি subtopic heading-এর পাশে question count থাকবে; নতুন প্রশ্ন যোগ হলে count আপডেট হবে।
- subtopic-গুলো count-এর descending order-এ সাজানো থাকবে (সর্বাধিক count উপরে)।
- মোট count ট্র্যাক হবে `1. All-previous-year-answer/mcq-answers/suggestion/mcq-question-count.md`-এ।

## Folder structure
```
1. All-previous-year-answer/
  mcq-answers/            ← বিষয়ভিত্তিক .md (প্রশ্ন+অপশন+উত্তর+explanation)
    suggestion/mcq-question-count.md
  written-answers/        ← লিখিত অংশ (পরে)
```
