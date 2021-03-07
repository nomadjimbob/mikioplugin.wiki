![](https://raw.githubusercontent.com/nomadjimbob/nomadjimbob/master/wiki/mikioplugin/images/quiz.gif)

Add simple multiple choice quizzes to your site


## Example Syntax
```
<quiz>
<quiz-item choice question="What is the best animal?" text="I don't know" options="dog|cat" answer="cat">
<quiz-item choice question="What is the best food?" options="chicken|fish" answer="chicken">
<quiz-item choice question="What is the fruit?" options="banana|apple" answer="apple">
</quiz>
```

## Attributes (Quiz item)
**choice**: Sets the quiz item type to a choice\
**question**: The question to ask for this quiz item\
**text**: Descriptive text for the quiz item\
**options**: Options for the quiz item, separated by the pipe (|) character\
**answer**: The answer to this quiz item