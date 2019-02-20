# Objective
Add a new magazine issue to the slider on https://www.stanforddaily.com/category/magazine/
![image](https://user-images.githubusercontent.com/1689183/53065246-b8f3ff00-347f-11e9-91c3-91dc4d8b5df7.png)


# Steps
1. go to https://issuu.com/home/published and sign in with eic@stanforddaily.com account
![image](https://user-images.githubusercontent.com/1689183/53065043-e7bda580-347e-11e9-9eab-9729efd7e379.png)
2. click add to website -> add to website
![image](https://user-images.githubusercontent.com/1689183/53065066-f906b200-347e-11e9-8046-1c90120d0ba3.png)
3. click "get code"
![image](https://user-images.githubusercontent.com/1689183/53065094-1b98cb00-347f-11e9-9868-d42a529ecd8a.png)
4. see that the id is equal to "28430991/67880779"

5. Get an image of the article cover from the magazine editor, then upload it to wordpress and click on the image in the media tab.
![image](https://user-images.githubusercontent.com/1689183/53065165-5b5fb280-347f-11e9-9cae-9619ffd17ee6.png)

6. Get the attachment id from the url (in this case, it is "1149963")

7. Add a new entry to https://github.com/TheStanfordDaily/stanforddaily-website/blob/c7c48f8dfd8f23bd8c40198b18d8246531e80643/wp-content/themes/jnews-child/category-magazine.php#L107, for example:

```
    array("volume" => "III",
        "issue" => "3",
        "date" => "02.19.19",
        "id" => "28430991/67880779",
        "image" => 1149963),
```