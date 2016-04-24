<?php
require_once("connect.php");
?>
<?php
require_once 'google/config.php';
if (!isset($_SESSION["user_id"]) && $_SESSION["user_id"] =="")
?>
  <?php if ($_SESSION["e_msg"] <> "") { ?>
  <?php } ?>
  <?php if ($_SESSION["new_user"] == "yes") { ?>
  <?php } else { ?>
  <?php } ?>
<!DOCTYPE html>
<html lang="en">
     <head>
     <title>Home</title>
     <meta charset="utf-8">
     <link rel="icon" href="images/favicon.ico">
     <link rel="shortcut icon" href="images/favicon.ico" />
     <link rel="stylesheet" href="css/style.css">
     <script src="js/jquery.js"></script>
     <script src="js/jquery-migrate-1.1.1.js"></script>
     <script src="js/jquery.equalheights.js"></script>
     <script src="js/jquery.ui.totop.js"></script>
     <script src="js/jquery.easing.1.3.js"></script>
     <script>
        $(document).ready(function(){
          $( ".block1" ).mouseover(function() {
            $(this).addClass( "blur" );
          });
          $( ".block1" ).mouseout(function() {
            $(this).removeClass( "blur" );
          });
          $().UItoTop({ easingType: 'easeOutQuart' });
        }) 
     </script>
     <!--[if lt IE 8]>
       <div style=' clear: both; text-align:center; position: relative;'>
         <a href="http://windows.microsoft.com/en-US/internet-explorer/products/ie/home?ocid=ie6_countdown_bannercode">
           <img src="http://storage.ie6countdown.com/assets/100/images/banners/warning_bar_0000_us.jpg" border="0" height="42" width="820" alt="You are using an outdated browser. For a faster, safer browsing experience, upgrade for free today." />
         </a>
    <![endif]-->
    <!--[if lt IE 9]>
    
      <script src="js/html5shiv.js"></script>
      <link rel="stylesheet" media="screen" href="css/ie.css">
    <![endif]-->
    <!--[if lt IE 10]>
      <link rel="stylesheet" media="screen" href="css/ie1.css">
    <![endif]-->
    
     </head>
     <body class="page1">

<!--==============================header=================================-->
 <header>
<h5>Your email id is:<?php echo $_SESSION["email"]; ?></span></h5> 
 <a href="<?php echo LOGOUT_URL; ?>">
    Logout
    </a>
  <div class="container_12">
   <div class="grid_12"> 
    <div class="socials">
      <a href="#"></a>
      <a href="#"></a>
      <a href="google/login.php"></a>
      <a href="#" class="last"></a>
    </div>
    <h1><a href="index.html"><img src="images/kopi.jpg" alt="Boo House"></a> </h1>
    <div class="menu_block">
	

    <nav id="bt-menu" class="bt-menu">
        <a href="#" class="bt-menu-trigger"><span>Menu</span></a>
        <ul>
          <li class="current bt-icon "><a href="index.html">Home</a></li>
         <li class="bt-icon"><a href="index-1.html">About</a></li>
         <li class="bt-icon"><a href="index-2.html">Menu</a></li>
         <li class="bt-icon"><a href="index-3.html">Blog</a></li>
         <li class="bt-icon"><a href="index-4.html">Pemesanan</a></li>
        </ul>
      </nav>
    
 <div class="clear"></div>
</div>
<div class="clear"></div>
          </div>
      </div>
</header>

<!--==============================Content=================================-->

<div class="content"><div class="ic"></div>
<a href="index-2.html" class="block1">
  <img src="images/img_mocha.jpg" alt="">
  <span class="price"><span>Mochacino Coffee</span><span><small>$</small> 5</span><strong></strong></span>
</a>
<a href="index-2.html" class="block1">
  <img src="images/drink-cappuccino-coffee-mocha-cup-saucer-cakes-sweet-picture-hd-wallpaper-.jpg" alt="">
  <span class="price"><span>Cappucino Coffe</span><span><small>$</small> 35.45</span><strong></strong></span>
</a>
<a href="index-2.html" class="block1">
  <img src="images/long-black.jpg" alt="">
  <span class="price"><span>Espresso Coffee</span>
<span><small>$</small> 50.10</span><strong></strong></span>
</a>

  <div class="container_12">
    <div class="grid_12">
      <h3>Jenis Biji Kopi</h3>
    </div>
    <div class="grid_3">
      <div class="box maxheight">
        <img src="images/050315100_1422952333-Kopi.jpg" alt="">
        <div class="title">Biji Kopi Putih</div>
        Biji Kopi Putih
        <br>
        
      </div>
    </div>
    <div class="grid_3">
      <div class="box maxheight">
        <img src="images/2.-Hawaii-Kona-Coffee.jpg" alt="">
        <div class="title">Biji Kopi Kona</div>
        Biji Kopi Kona
        <br>
        
      </div>
    </div>
    <div class="grid_3">
      <div class="box maxheight">
        <img src="images/kopi-luwak.jpg" alt="">
        <div class="title">Biji Kopi Luwak</div>
        Biji Kopi Luwak
        <br>
        
      </div>
    </div>
    <div class="grid_3">
      <div class="box maxheight">
        <img src="images/kaffee_arabica1.jpg" alt="">
        <div class="title">Biji Kopi Arabika</div>
        Biji Kopi Arabika 
        <br>
        
      </div>
    </div>
  </div>
</div>

<!--==============================footer=================================-->

<footer>    
  <div class="container_12">
    <div class="grid_6 prefix_3">
      <a href="index.html" class="f_logo"><img src="images/kopi.png" alt=""></a>
      <div class="copy">
      <a href="#"></a> <br> <a href="http://www.templatemonster.com/" rel="nofollow"></a>
      </div>
    </div>
  </div>
</footer>
     <script>
      $(document).ready(function(){ 
         $(".bt-menu-trigger").toggle( 
          function(){
            $('.bt-menu').addClass('bt-menu-open'); 
          }, 
          function(){
            $('.bt-menu').removeClass('bt-menu-open'); 
          } 
        ); 
      }) 
    </script>
</body>
</html>