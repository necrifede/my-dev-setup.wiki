this creates a button with neumorfism

```html
<!DOCTYPE html>
<html lang="en">
    <head>
    </head>
    <body>
        <button>Click aqui</button>
        <style>
            body {
                background-color: #eee;
            }
            button {
                background-color: transparent;
                font-weight: semibold;
                color: #444;
                font-size: 1rem;
                padding: 1rem 1.5rem;
                border: 2px solid #eee;
                border-radius: 0.5rem;
                cursor: pointer;
                transition: all 1s ease;
                box-shadow: 0.5rem 0.5rem 1rem #ccc, -0.5rem -0.5rem 1rem #fff;
            }
            button:hover {
                box-shadow: 0.5rem 0.5rem 1rem #fff, -0.5rem -0.5rem 1rem #ccc;
            }
            button:active {
                box-shadow: inset 0.2rem 0.2rem 1rem #fff, inset -0.2rem -0.2rem 1rem #ccc;
            }
        </style>
    </body>
</html>
```