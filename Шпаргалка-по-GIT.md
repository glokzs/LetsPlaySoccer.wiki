**1. Перед началом задачи, вы должны находиться на ветке `master`, если нет то переходим:**
> git checkout master


**2. Обновляем брэнч `master`:**
> git pull


**3. Выполняете тут задачу.**


**4. Сохраняем ваши изменения в `stash`:**
> git stash


**5. Чтобы не было конфликтов с другими изменениями, обновляем `master` (вдруг ветка уже обновилась)**
> git pull


**6. Обратно со `stash`а вытаскиваем ваши изменения:**
> git stash pop

**7. Если возникли конфликты, то решаем. Если нет, то отлично. Идем дальше.**

**8. Создаем новый брэнч и переходим в него:**
> git checkout -b `my_branch`

_Вместо `my_branch` придумайте свое название_


**9. Индексируйте изменения:**
> git add .


**10. Закомитьте:**
> git commit -m "#issueNumber Back | Front: comment"


**11. Можно теперь пушить:**
> git push --set-upstream origin `my_branch`


**12. [На портеле GitHub](https://github.com/sound0terror/LetsPlaySoccer/branches) создаем пул реквест, указываем Капитана как ревьюер**

![photo_2019-07-26_15-16-50](https://user-images.githubusercontent.com/43925943/61941471-62a06480-afb9-11e9-84b2-fcc988e5d49a.jpg)