# Iteration 1 Domain Model UML
![Diagram 2024-09-08 19-00-17](https://github.com/user-attachments/assets/8d50dabb-9c33-4e65-a6ea-a7bc9ede4aab)

# Iteration 2 Domain Model UML
![Diagram 2024-09-08 19-01-48](https://github.com/user-attachments/assets/bc1bdbdd-2463-4236-8822-958a2c682082)

# Iteration 3&4 Domain Model UML
![Diagram 2024-09-08 19-11-56](https://github.com/user-attachments/assets/4ed5ec58-7f37-4258-8b26-b7eb95b17a1c)
<br>
```python
@property
def vote(self):
    """Return the votes for this choice"""
    return Vote.objects.filter(choice=self).count()
```
This method is used to count the number of votes.
