# Protecting Yourself Against An SQL Injection
If I wanted to protect my home against possible intruders, I could buy a camera, an alarm system, lock my doors or call the police, in the event of a home invasion, if you have a camera, the suspect will be identified and be put on a trial, where he will be judged Innocent until proven otherwise. When it comes to the internet, we take a different approach, we treat any user as a potential intruder until proven otherwise. Now, what if I want to protect my web application against possible intruders ? I can't buy a camera, or call the police and ask them to fix my code ! 
Protecting yourself against these types of attacks might seem tricky, but in fact, it is not as tricky as it seems,
many tools and resources are available online, for free, that will guide you through the process of securing your web application against all kind of attacks, not just SQL Injections, but this document will only cover SQL Injections, I invite you to read the rest of my wiki for different type of attacks and how to prevent them, now, without further redo, let's get into the subject, today I will present you way to secure your web application against SQL Injections.

## Never Trust The User's Input

**NEVER** trust anybody's input, treat user input as malicious unless proved otherwise !

What I mean by this, is that you need to ensure that your user's input only contains characters that are allowed where they should be allowed. There is no possible case where a user should type ``<script>`` or these kind of [Unicode characters](https://home.unicode.org/) ``=, "", OR, {, ;`` inside a password or email field, if a user tries to enter these, it is definitly a malicious attempt and you should have filters in place to ensure that nobody can type these

## Validate Input String Server-Side

