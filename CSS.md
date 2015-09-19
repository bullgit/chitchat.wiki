# CSS at Chitchat

We decided to use vanilla CSS to create Chitchat, and to keep things clear, we decided to use our own methodology called **Light BEM**

- [Chain classes](#chain-classes)


## Chain classes

To write our components and keep css grouped we chain classes like this : 
```css
    .user {
      /* CSS Awesomeness */
    }    

    .user .-profile {
      /* CSS Awesomeness */
    }    

    .user .-profile .-avatar{
      /* CSS Awesomeness */
    }    
```