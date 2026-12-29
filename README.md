<img src="images/hero.svg" width="100%" alt="I'm proud to announce I almost got hacked. Can AI protect a small business from cyber attacks? By Brianna Verspeek. Run on Microsoft Azure.">

# Can AI protect a small business from cyber attacks?

**AI helps, but not on its own.** AI suggests, a person decides, software blocks.

I left an Azure virtual machine (a cloud computer) open online for five days in December 2026, on purpose. I ran eight tests and interviewed two New Zealand business owners to find out what works.

**[Read the full report (PDF)](report.pdf)** · [How I set it up](setup.md) · [My eight tests](tests.md) · [How I scored the options](options.md)

## What I found

### 1. 89 attackers tried to get in

<img src="images/attackers.svg" width="100%" alt="89 attackers tried to get in and none did. My security tool spotted 34 and never spotted 55. Each square is one attacker.">

They left 1,800+ failed login records. I count each IP address (internet address) as one attacker. My security tool was CrowdSec (a free tool that spots and blocks attackers), on its standard settings.

### 2. AI suggested a better rule

<img src="images/blocking.svg" width="100%" alt="My security tool blocked 2 of the 15 busiest attackers. The rule AI suggested would have blocked all 15. Checked on past attacks, not yet tested on new ones.">

CrowdSec caught fast attacks within seconds. It often missed slow or group attacks. I gave AI the login records of the 15 busiest attackers, and it suggested a rule that counts failed logins over a full day.

### 3. Blocking only paused the busiest attacker

<img src="images/returns.svg" width="100%" alt="The same attacker came back 13 times. It was blocked for 4 hours each time and was back within 11 minutes, every time.">

AI also suggested longer bans for repeat attackers: 24 hours, then 7 days.

### 4. AI caught the scams, but needed checking

<img src="images/emails.svg" width="100%" alt="AI spotted all 6 scam emails out of 12 made-up business emails. It still made simple mistakes, such as adding up its own results wrong.">

It found every scam three times in a row and marked no real emails as scams. It also gave an out-of-date address for reporting scams.

### 5. People stopped the real scams

The owners of Business A and Business B had both been sent a scam email from a fake supplier. Both scams failed because a person checked first.

## My answer

<img src="images/answer.svg" width="100%" alt="It helps, but not on its own. 1: AI suggests. 2: a person decides. 3: software blocks.">

I scored five options. The strongest was the basics, plus automatic blocking, plus AI review, with a person in charge. It scored 3.85 out of 5.

It was close. The basics alone scored 3.65, so a business with little time or money could start there:

1. Phone the supplier before changing any bank details.
2. Turn on two-factor authentication (a password plus a code).
3. Use long passwords and unusual usernames.

## Limits

- This was one small project: one virtual machine, one security tool, one AI assistant and two interviews.
- AI's suggested rule was only checked on past attacks.
- The test emails were made up, and written with help from AI.
- The option scores are my own judgement.
- I tested parts of my recommendation, not the full setup in a real business.

## Next steps

- Test AI's suggested rule on new attacks, and count how many real staff it locks out.
- Make each ban longer when an attacker comes back, and measure whether they give up.
- Interview owners who did pay a fake invoice, to learn why their checks failed.
- Compare several AI tools on real scam emails, with private details removed.

## How I used AI

An AI assistant supported me in planning, setting up and writing up this project. The experiments, interviews and conclusions are my own.

## About me

I'm Brianna Verspeek, an Information Systems major at the University of Auckland, graduating in 2028. I spent a semester on exchange at Stony Brook University, SUNY, in 2026.

I'm looking for internships, graduate and junior roles in tech project coordination, tech business analysis, or anywhere business meets technology. The whole project took six days and cost NZ$2.53 of student credit. The virtual machine has since been deleted.

<a href="https://www.linkedin.com/in/briannaverspeek"><img src="images/hire.svg" width="100%" alt="I almost got hacked. I'd rather get hired. Connect with Brianna Verspeek on LinkedIn."></a>
