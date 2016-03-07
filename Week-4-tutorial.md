This tutorial will cover the steps for a jquery solution for the following task:

- Create an HTML page with a button on it.
- When you click the button, show a modal using jQuery.
- When you click the greyed out background, hide the modal.
- When you click the [X] close button, hide the modal.

To clarify, a modal is a graphical control element subordinate to an application's main window which creates a mode where the main window can't be used.

##Create an HTML page with a button on it.##
In the HTML, you'll not only need to include the button, but also the element for the modal itself, which will initially be hidden via CSS properties. Below is the HTML for the button and the Modal. Note the class/Id names used, as I'll reference them later.

```
<div class="buttonDivContainer">
        <button type"btn" id="modalButton">DON'T CLICK THIS</button>
</div>
<div class="modalHolder">
   <div class="modal">
      <h1>POP GOES THE MODAL</h1>
      <br>
      <button class="modalX">[ X ]</button>
   </div>
</div>
```

And the default CSS styling for the `.modalHolder` class. `display: none` ensures the modal is hidden by default.
```
.modalHolder {
  display: none;
}
```

##When you click the button, show a modal using jQuery.##
```
$("#modalButton").on("click", function () {
    $(this).text("YOU FAILED");
    $(".modalHolder").addClass("revealed");
});
```

In plain english, when the user clicks on the element with ID `modalButton`, the text content of the element that was clicked, `$(this)` is changed to `YOU FAILED` and the class `revealed` is added to all elements with the `modalHolder` class. Here is the CSS Styling for the `revealed` class:

```
.modalHolder.revealed {
  display: block;
}
```
With that, we change the `display` property for all of these elements from `none` to `block`, making them visible on the page.

##When you click the greyed out background, hide the modal.##

```
$(".modalHolder").on("click", function () {
    $(".modalHolder").removeClass("revealed");
  });

$('.modal').click(function (e) {
    e.stopPropagation();
  });
```
Click events take effect not only when you click on the specified element, but also on any of its children, unless otherwise specified. In the first event function above, we create a click event for the entire .modalHolder element, and with the second, we specify that if an element with the `modal` class (or any of its children, including `.modalX` - see below) is clicked, we shouldn't do what we otherwise would (via the `.stopPropagation()` method).

##When you click the [X] close button, hide the modal.##

```
$(".modalX").on("click", function () {
    $(".modalHolder").removeClass("revealed");
  });
```

Finally, when we click on the button with class `modalX`, we DO want the modal to be hidden. Because it is a child element of `.modal`, for which we already disabled the functionality, we need to specify that we want to enable it specifically for this element, and that's exactly what we're doing here.

####Sources Cited####
1. https://en.wikipedia.org/wiki/Modal_window