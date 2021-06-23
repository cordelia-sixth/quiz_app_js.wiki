## ラジオボタンの値を取得するパターン

index.html
```
      <form id="quiz-form" name="quizForm">
        <ul>
          <li>
            <input type="radio" id="a" name="answer" value="a" class="answer" />
            <label id="a-text" for="a">Question</label>
          </li>
          <li>
            <input type="radio" id="b" name="answer" value="b" class="answer" />
            <label id="b-text"  for="b">Question</label>
          </li>
          <li>
            <input type="radio" id="c" name="answer" value="c" class="answer" />
            <label id="c-text"  for="c">Question</label>
          </li>
          <li>
            <input type="radio" id="d" name="answer" value="d" class="answer" />
            <label id="d-text"  for="d">Question</label>
          </li>
        </ul>  
      </form>
    </div>
```

script.js
```
const answerEls = document.querySelectorAll('.answer');

let answer = undefined;

answerEls.forEach(answerEl => {
  if (answerEl.checked) {
    answer = answerEl.id;
  }
});

return answer;
```