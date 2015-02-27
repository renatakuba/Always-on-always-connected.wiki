<!DOCTYPE html>
<html>
<head>
  <title>Brazilian food</title>
       <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
        <link rel="stylesheet" href="http://code.jquery.com/mobile/1.4.2/jquery.mobile-1.4.2.min.css" /> 
        <script src="http://code.jquery.com/jquery-1.10.1.min.js"></script>
        <script src="http://code.jquery.com/mobile/1.4.2/jquery.mobile-1.4.2.min.js"></script>
</head>

<body>
  <div data-role="page" id="article1">
    <div data-role="header" data-theme="b" data-position="fixed" data-id="footer">
      <h1>Brazilian</h1>
    </div>
    <div data-role="content">
      <img src="img/open.jpg" alt="open" />
    </div>
  </div>

  <div data-role="page" id="article2">
    <div data-role="header" data-theme="b" data-position="fixed" data-id="footer">
      <a href="#article1" data-icon="home" data-iconpos="notext">Home</a>
      <h1>Foods</h1>
    </div>
    <div data-role="content">
           
            <ul>
                <li>
                    <h1>Feijoada</h1>
                    <img src="img/feijoada.jpg" alt="feijoada" />
                    <p> Feijoada is a delicious stew of pork and black beans that's traditionally served over rice with fresh orange slices. </p>
                    </a>
                </li>

                    <li>
                    <h1>Brigadeiro</h1>
                    <img src="img/brigadeiro.jpg" alt="brigadeiro" />
                    <p> A traditional candy from Brazil that is typically served at parties. It tastes like chocolate-caramel and is very easy to make. </p>
                    </a>
                </li>

                    <li>
                    <h1>Acai</h1>
                    <img src="img/acai.jpg" alt="acai" />
                    <p> An acai bowl is a a thick-blended smoothie of frozen acai berries that is poured into a bowl and topped with all sorts of fresh fruit and crunchy granola. </p>
                    </a>
                </li>
            </ul>
    </div>
  </div>

  <div data-role="page" id="article3">
    <div data-role="header" data-theme="b" data-position="fixed" data-id="footer">
      <a href="#article1" data-icon="home" data-iconpos="notext">Home</a>
      <h1>Drinks</h1>
    </div>
    <div data-role="content">
         <style background="green"></style>
         <ul>
                <li>
                    <h1>Caipirinha</h1>
                    <img src="img/caipirinha.jpg" alt="caipirinha" />
                    <p> Caipirinha is Brazil's national cocktail, made with cachaça, sugar and fruit, most commonly lime. Cachaça is Brazil's most common distilled alcoholic beverage.  </p>
                    </a>
                </li>

                    <li>
                    <h1>Agua de coco</h1>
                    <img src="img/agua.jpg" alt="agua" />
                    <p> Coconut water is the clear liquid inside young green coconuts. Very low in fat, coconut water is a favorite drink of Brazilians all over. </p>
                    </a>
                </li>

                    <li>
                    <h1>Cachaca</h1>
                    <img src="img/51.jpg" alt="cachaca" />
                    <p> Cachaça is a distilled spirit made from sugarcane juice. Also known as aguardente, pinga, caninha or other names, it is the most popular distilled alcoholic beverage in Brazil. </p>
                    </a>
                </li>
            </ul>
    </div>
    </div>


<script type="text/javascript">
$(document).on('swipeleft', '.ui-page', function(event){    
    if(event.handled !== true) // This will prevent event triggering more then once
    {    
        var nextpage = $.mobile.activePage.next('[data-role="page"]');
        // swipe using id of next page if exists
        if (nextpage.length > 0) {
            $.mobile.changePage(nextpage, {transition: "slide", reverse: false}, true, true);
        }
        event.handled = true;
    }
    return false;         
});

$(document).on('swiperight', '.ui-page', function(event){     
    if(event.handled !== true) // This will prevent event triggering more then once
    {      
        var prevpage = $(this).prev('[data-role="page"]');
        if (prevpage.length > 0) {
            $.mobile.changePage(prevpage, {transition: "slide", reverse: true}, true, true);
        }
        event.handled = true;
    }
    return false;            
});
</script>
</body>
</html>