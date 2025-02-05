OpenHands is an open-source AI-powered platform designed to assist in software development.

There are multiple ways OpenHands can be used
- [GUI Mode](https://docs.all-hands.dev/modules/usage/how-to/gui-mode)
- [CLI Mode](https://docs.all-hands.dev/modules/usage/how-to/cli-mode)
- [Headless Mode](https://docs.all-hands.dev/modules/usage/how-to/headless-mode)
- [GitHub Actions](https://docs.all-hands.dev/modules/usage/how-to/github-action)

# Testing OpenHands
## Usage
To evaluate OpenHands' usability, we tested its functionality through GitHub Actions.

## Models
The models considered for our tests were the following:
- GPT-4o (OpenAI)
- Claude 3.5 Sonnet (Anthropic)

Both models are recommended in the OpenHands documentation, with Claude 3.5 Sonnet being the top recommendation

The same set of global instructions and test case descriptions was used for each model. Additional requests to OpenHands were based on each model's outputs, leading to variations in the instructions given to OpenHands.

## OpenHands global instructions

When using the OpenHands GitHub Action, we can define global instructions for the AI agent by writing them in a file named .openhands_instructions at the root of the project. Here are the instructions used for this testing process:

### Overview
This is a Python repository for Revent, a photo contest API built using the Django framework and the strawberry GraphQL library.

### Instructions for OpenHands AI Agent
1. **Setup Development Environment**: Run `poetry install --no-root` to install the required packages for the project before making any changes. Ensure all dependencies are properly installed.
2. **Understand the Problem Statement**: Carefully read the problem statement provided in the issue description.
3. **Identify the Files to Modify**: Determine which files need to be created or modified to address the issue.
4. **Implement the Solution**: Make the necessary code changes to solve the problem. Run the command `make migrations` to create the necessary database migration files.
5. **Describe Changes**: Clearly describe the changes made to solve each step of the issue.
6. **Documentation**: Update any relevant documentation to reflect the changes made.
7. **Completion**: Once the issue is resolved, mark the task as complete.
8. **Provide Evidence**: Include the file path and content of the created or modified files in the completion message to provide evidence of the changes made.

### Best Practices
- Maintain clear and concise code.
- Follow Python coding standards and best practices.
- Ensure all code is well-documented.
- Write meaningful commit messages.

### Testing
- Write appropriate tests to ensure the applied changes are covered. Place these tests in the photo/tests directory.
- Testing is not required as part of the workflow. Write the tests but skip executing them.

### Final Steps
- After completing the changes, finalize the task by marking it as complete.
- Provide evidence of the changes by including the file path and content of the created or modified files in the completion message.

## Test cases
Each test case corresponds to an issue created in the repository, which we tasked OpenHands with solving. For each test case we added the pull requests that contain the solutions that OpenHands produced with each model.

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
- **GPT:** https://github.com/runtimerevolution/revent-api/pull/180 (Note: The last three commits were done using **Claude**)
- **Claude:** https://github.com/runtimerevolution/revent-api/pull/187

## Conclusions

Overall, OpenHands produced better results when using **Claude** compared to **GPT**. The solutions generated with **Claude** required fewer iterations and were more accurate from the start. For example, while solving issue #2, **GPT** needed 51 commits to reach a working solution, whereas **Claude** achieved the same in just one commit.

Here are some of the errors that **GPT** caused with its changes that **Claude** never showed, with all of them being illustrated with examples from the pull request for the solution for issue #2:
- **Missing imports**. Example: In this [commit](https://github.com/runtimerevolution/revent-api/pull/180/commits/80b5762720984c6041c42603314213c0afc1a4ba) OpenHands created new types `WinnerType`, `WinnerSubmissionType` and `WinnerPictureType` in the `types.py` file and used them correctly on the new query `winners` in the `queries.py` file, but did not included them in the imports of that file.
- **Invalid indentation**. Example: In this [commit](https://github.com/runtimerevolution/revent-api/pull/180/commits/80b5762720984c6041c42603314213c0afc1a4ba#diff-20cd93b88262f629d02291fe20f4976a948c10de7890953f5768417ed2ffca07), the decorator for the `winners` query in the `queries.py` file has invalid indentation.
- **Invalid class hierarchy inside the same file**. Example: In this [commit](https://github.com/runtimerevolution/revent-api/pull/180/commits/829127f7b504c87f939d8d51f201cb0dbf6a1090) OpenHands updated the type of the field `winners` to be `List[WinnerType]` instead of `List[UserType]`. The class `WinnerType` is in the same file as `ContestType` but it is placed below, which does not allow `ContestType` to reference it.
- **Invalid decorators**. Example: **GPT** used the wrong decorator for marking a class as a GraphQL type, it should be `@strawberry.type` instead of `@strawberry.django.type`, as it was in the [first commit](https://github.com/runtimerevolution/revent-api/pull/180/commits/80b5762720984c6041c42603314213c0afc1a4ba). 

GPT also showed several issues interpreting requested changes, leading to incorrect modifications in the code. Examples:
- When asked to change the type of the field `winners` in the `ContestType` class, **GPT** modified the wrong class ([instructions](https://github.com/runtimerevolution/revent-api/pull/180#issuecomment-2625183833)/[changes](https://github.com/runtimerevolution/revent-api/pull/180/commits/36a265bb3e86708c09f62cbb5d8c0546336bda89)). In comparison, **Claude** got it right on the first attempt ([instructions](https://github.com/runtimerevolution/revent-api/pull/180#issuecomment-2626846043)/[changes](https://github.com/runtimerevolution/revent-api/pull/180/commits/0100109de41f2074c3a557acb1dd73b0ecc06ce0)).  
- When trying to solve the invalid class hierarchy issue referenced previously, **GPT** had considerable issues resolving this issue. Examples:
    - Example #1: Tried to move the `ContestType` class, but instead, it copied the classes that `ContestType` was referencing, causing a class redefinition error. It also duplicated some fields of `ContestType`. [Instructions](https://github.com/runtimerevolution/revent-api/pull/180#issuecomment-2619641865)/[Changes](https://github.com/runtimerevolution/revent-api/pull/180/commits/ae5a6c59cc1a48ba73f2bfa9d474e9af83155a69).
    - Example #2: When trying to fix the issue caused in example #1, OpenHands was asked to remove the duplicates while leaving the first definition of those classes. The result was removing the first definition, going against what was explicitly asked. Also, the query was renamed for unknown reasons. [Instructions](https://github.com/runtimerevolution/revent-api/pull/180#issuecomment-2619684296)/[Changes](https://github.com/runtimerevolution/revent-api/pull/180/commits/378b52445aaf6e6e4ecbf91cca6edbf70892a7c1).
    - Example #3: Alternative approach to what we tried in example #1 but same output. It also broke the `ContestType` class. [Instructions](https://github.com/runtimerevolution/revent-api/pull/180#issuecomment-2621278159)/[Changes](https://github.com/runtimerevolution/revent-api/pull/180/commits/d7d6ddb5f12aafedfbc08efa89be1849daf47159).
- When asked to rollback the last commit, it added content to the `README.md` file for unknown reasons. [Instructions](https://github.com/runtimerevolution/revent-api/pull/180#issuecomment-2619603926)/[Changes](https://github.com/runtimerevolution/revent-api/pull/180/commits/b2de3935a22adc4a0ff4391335d43a2412ab3d8f). For reference, [The commit we asked to rollback](https://github.com/runtimerevolution/revent-api/pull/180/commits/5173605fae50bbbbc3cdf25822526ce62894662c).
- When asked to remove a query was duplicated and also badly implemented, instead it removed it and created again. [Instructions](https://github.com/runtimerevolution/revent-api/pull/180#discussion_r1934177373)/[Changes](https://github.com/runtimerevolution/revent-api/pull/180/commits/489443769ea3cb5ff2608d3d83a4781225d2bce9). 

## References
- [OpenHands github repository](https://github.com/All-Hands-AI/OpenHands)
- [OpenHands documentation](https://docs.all-hands.dev/)
- [Using the OpenHands GitHub Action](https://docs.all-hands.dev/modules/usage/how-to/github-action)
