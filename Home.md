## Test cases

### Issue #1 - Add timestamps to models

**Description:** Add the date fields `created_at` and `updated_at` to all models. Both fields must be nullable.

**Pull requests:**
- **GPT:** https://github.com/runtimerevolution/revent-api/issues/173
- **Claude:** https://github.com/runtimerevolution/revent-api/issues/184

### Issue #2 - Create winners view

We need to create a new GraphQL view that returns the winners of each contest held.

The response must be a set of contests with at least one winner, with each contest containing the list of winners. With which winner we also want the contest submission that the user won the contest with, which must include the picture (name and file) and the number of votes received. Consider the following JSON representation of the expected result:

```
{
    "title": string,
    "description": string,
    "prize": string,
    "voting_draw_end": string,
    "winners": [
        {
            "name_first": string,
            "name_last": string,
            "submission": {
                "picture": {
                    "name": string,
                    "file": string,
                }
                "number_votes": int
            }
        }
    ]
}
```

The response must be ordered by the date the contest ended.

**Pull requests:**
- **GPT:** https://github.com/runtimerevolution/revent-api/pull/180
- **Claude:** https://github.com/runtimerevolution/revent-api/pull/187


## Models
Models considered:
- GPT-4o (OpenAI)
- Claude 3.5 Sonnet (Anthropic)

These two models are in the list of recommended models in the OpenHands documentation, with the Claude 3.5 Sonnet being the most recommended. 

## Conclusions

In general, OpenHands showed better results when using Claude in comparison do GPT. When looking at the pull requests for the solutions for each issue its possible to see that it took considerable less tries to get a working solution (including tests) when using Claude. Issue #2 in particular, while with GPT it took 51 commits to get to a working solution for issue #2, with Claude it took only one for the same solution.

Here are some of the errors that GPT caused with its changes that Claude never showed, with all of them being illustrated with examples from the pull request for the solution for issue #2:
- **Missing imports**. Example: In this [commit](https://github.com/runtimerevolution/revent-api/pull/180/commits/80b5762720984c6041c42603314213c0afc1a4ba) OpenHands created new types `WinnerType`, `WinnerSubmissionType` and `WinnerPictureType` in the `types.py` file and used them correctly on the new query `winners` in the `queries.py` file, but did not included them in the imports of that file.
- **Invalid indentation**. Example: In this [commit](https://github.com/runtimerevolution/revent-api/pull/180/commits/80b5762720984c6041c42603314213c0afc1a4ba#diff-20cd93b88262f629d02291fe20f4976a948c10de7890953f5768417ed2ffca07), the decorator for the `winners` query in the `queries.py` file has invalid indentation.
- **Invalid class hierarchy inside the same file**. Example: In this [commit](https://github.com/runtimerevolution/revent-api/pull/180/commits/829127f7b504c87f939d8d51f201cb0dbf6a1090) OpenHands updated the type of the field `winners` to be `List[WinnerType]` instead of `List[UserType]`. The class `WinnerType` is in the same file as `ContestType` but it is placed below, which does not allow `ContestType` to reference it.

## References
- [OpenHands github repository](https://github.com/All-Hands-AI/OpenHands)
- [OpenHands documentation](https://docs.all-hands.dev/)
- [Using the OpenHands GitHub Action](https://docs.all-hands.dev/modules/usage/how-to/github-action)
