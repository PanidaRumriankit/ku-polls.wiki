# Iteration 1 Domain Model UML
![Diagram 2024-09-08 19-00-17](https://github.com/user-attachments/assets/8d50dabb-9c33-4e65-a6ea-a7bc9ede4aab)

Question have 2 attributes, question_text(question) and pub_date(the day the question is published). Choice have 2 attributes, choice_text(choice) and votes(number of votes). Each question can have many choices.

# Iteration 2 Domain Model UML
![Diagram 2024-09-08 19-01-48](https://github.com/user-attachments/assets/bc1bdbdd-2463-4236-8822-958a2c682082)

Question has one more attribute, end_date(the day the question is ended).

# Iteration 3&4 Domain Model UML
![Diagram 2024-09-16 21-10-14](https://github.com/user-attachments/assets/8154409d-df14-4d76-8db0-2a9d56b39225)

Accept a vote if it is from authenticated user. Each user has only 1 vote per question.

```python
@property
def vote(self):
    """Return the votes for this choice"""
    return Vote.objects.filter(choice=self).count()
```
This method is used to count the number of votes instead of vote attribute from previous domain model.
