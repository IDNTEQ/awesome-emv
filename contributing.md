# Contributing

Pull requests are welcome, including ones that add competitors of IDNTEQ or projects that replace an existing entry. Please read the criteria below first. By contributing you agree to the [code of conduct](code-of-conduct.md).

## What belongs here

An entry has to be useful to someone who builds, tests, certifies or studies EMV card payments, or the standards next to it: ISO 7816, ISO 8583, PIN handling, payment key management, contactless and card-not-present authentication.

Every entry must meet all of these:

- **It exists and works.** The link returns the page or repository, and the project does what its description says.
- **It is maintained, or it is still the reference.** Prefer projects with activity in the last two years. An older project can stay if nothing has replaced it and it still works; archived repositories are not listed.
- **It is free to read or use, or it is a book.** Open-source code, free online tools and free documents. Paid standards are linked to their official catalogue page. Commercial products are not listed, except free tools and documentation published by a company.
- **It is the official source.** Link specifications to the publisher (EMVCo, ISO, PCI SSC), papers to the conference or the authors' page, and books to the publisher or a catalogue. Do not link copies of specifications hosted elsewhere.
- **It is documented.** A README or page that explains what the project does and how to use it.

## What does not belong here

- Leaked, confidential or licensed payment scheme documents, or links to copies of them.
- Tools whose purpose is card cloning, skimming, relay for fraud, or any other fraud. Defensive and academic security research is welcome.
- Affiliate or tracking links, link shorteners and referral codes.
- Generic cryptography or networking libraries with no payment-specific use.

## How to add an entry

1. Search the list first to avoid duplicates.
2. Put the entry in the section and language group that fits, at the end of the group.
3. Use this format:

   ```md
   - [Name](https://link) - Description.
   ```

4. Write the description yourself. One plain sentence on what it does, starting with a capital letter and ending with a full stop. Add the language or licence in brackets where that helps. No marketing language.
5. One entry per pull request. Explain in the pull request why the entry is useful and, if you made or work on it, say so.
6. Check the list with [awesome-lint](https://github.com/sindresorhus/awesome-lint) before submitting:

   ```sh
   npx awesome-lint
   ```

## Maintainer's projects

The list is maintained by [IDNTEQ](https://idnteq.net). IDNTEQ's own tools are marked *(maintainer's project)* and are held to the same criteria as every other entry. If you think one of them does not meet the criteria, or that a better alternative is missing, open an issue or a pull request.

## Removing or updating entries

Open a pull request or an issue if a link is broken, a project has been abandoned or archived, or a description is wrong.
