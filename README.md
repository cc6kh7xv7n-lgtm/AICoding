    
    PROMPT USED TO GENERATE THIS REFACTORED CODE:

    I have this broken HTML pricing card component with several issues:

    Original broken code:
    <!DOCTYPE html>
    <html>
    <head>
    <style>
    .pricing {
    width: 300px;
    margin: auto;
    background-color: #fff;
    box-shdow: 0 0 10px #ccc;
    padding: 10px;
    text-align: left;
    }

    .title {
    font-size: 22px;
    font-weight: bold;
    }

    .price {
    font-size: 18px;
    color: green;
    }

    .features {
    list-style: none;
    padding-left: 0;
    }

    .features li {
    padding: 4px;
    border-bottom: 1px solid #eee;
    }

    .btn {
    background: blue;
    color: white;
    padding: 10px 20px;
    border: none;
    margin-top: 10px;
    }

    .btn:hover {
    background: darkblue;
    }
    </style>
    </head>
    <body>

    <div class="pricing">
    <h2 class="title">Basic Plan<h2>
    <p class="price">$9.99 /month</p>

    <ul class="features">
    <li>1 GB Storage</li>
    <li>Basic Support</li>
    <li>All Core Features</li>
    </ul>

    <button class="btn">Start Trial</button>
    </div>

    </body>
    </html>

    Please help me:
    1. Fix all the bugs in this code (CSS typos, HTML errors, etc.)
    2. Improve the styling to make it more modern and responsive
    3. Refactor it into a reusable JavaScript component that can be called like:
       createPricingCard(title, price, featuresArray, buttonText)
    4. Make the button interactive with a click handler
    5. Add proper semantic HTML and accessibility features
    6. Include usage examples showing multiple pricing cards
    7. Ensure the component is modular and easy to customize

    The final result should be a complete HTML file with embedded JavaScript that demonstrates the reusable pricing card component.
   