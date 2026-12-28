# Assessment questions

## Python debugging (main study)

The function `findMaxProduct` is supposed to take a list of integer numbers (`nums`) and return the maximum product of any two numbers included in the list.

```python
def findMaxProduct(nums):
    """
    Finds the maximum product of any two numbers in the list.

    Parameters:
    nums (list of int): The list of integer numbers.

    Returns:
    int: The maximum product of any two numbers.
    """
    max_num = max(nums)
    nums.remove(max_num)  # Remove the max number
    second_max = max(nums)  # Find the next largest number
    return max_num * second_max
```

This function implementation has more than one issue. Write a short, high-level English language description of TWO of these possible issues.

## Satellite images and norms (pilot study)

You are working with satellite images to monitor deforestation. The images are represented as large numerical matrices, one matrix for each time instance. Each matrix row corresponds to different measurements (e.g., temperature, vegetation index, soil moisture), and each column corresponds to a different location. All measurements are normalized so that differences in variance between them do not affect the analysis.

- You read that you can use the norm to measure how much the landscape has changed over time. Should you take the norm of the difference between two images or the difference of the norms of each image?
- Explain your answer above.
- For this specific example (satellite images to monitor deforestation), what does a larger norm value indicate compared to a smaller one?
