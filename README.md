# AAMP Explorer

The website for [AAMP 3.0](https://github.com/IABTechLab/AAMP), IAB Tech Lab's Agentic Advertising Management Protocols. It shows how AI agents buy and sell advertising with Buyer Passport, OpenProposal and Proposal Store, for every channel, with quick starts and guides for builders.

It includes the full [OpenProposal 1.0](https://github.com/IABTechLab/OpenProposal) documentation, which used to be a site of its own here.

| Part | Status |
| :--- | :--- |
| [OpenProposal 1.0](https://github.com/IABTechLab/OpenProposal) | Released |
| [AAMP protocol](https://github.com/IABTechLab/AAMP/blob/main/spec/aamp-3.0.md) | Working draft |
| [Buyer Passport](https://github.com/IABTechLab/buyer-passport) | Working draft |
| [Proposal Store](https://github.com/IABTechLab/proposal-store) | Working draft towards RC1 |

Where the site and a specification differ, the specification wins.

## Viewing

Served with GitHub Pages from the root of `main`. To view locally, open `index.html` in a browser; there is no build step.

## Object model detail

`spec-detail.js` is generated from the OpenProposal specification. Regenerate it when the specification changes:

```
python3 tools/build-spec-detail.py path/to/openproposal-3.0.md > spec-detail.js
```

## Contributing

Comments and changes to a specification go to its own repository, linked above. Fixes to the site itself can come here as a pull request.
