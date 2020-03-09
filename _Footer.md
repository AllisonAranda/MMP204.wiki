*{
    margin:0;
    padding:0;
    border:none;
}

body{
    font-family: 'Alegreya Sans';
}



.container{  
    max-width: 1140px;
    padding:16px;
    padding-top:16px;
    position:relative; /* acts as a ref point to posotioned elements inside it*/

}

/* Header and Nav Styles */

header{
    
    text-align: center;
}

header img{
    max-width:90%;
}

h2{
    font-size:1.2em;
}

nav{
    text-align: center;
}

.menu-button{
    
}
    
.main-menu ul{
    display:none;
    list-style-type: none;
    border: solid 1px #333;
    position:absolute;
    right:16px;
    background-color: #fff;
    width: 200px;

    
}
.main-menu li{
    height:36px;
    padding-top:6px;
    margin-bottom: 6px;
    border-bottom: solid 1px #333;
    padding-left:1em;
}

.main-menu li:last-child{
   border-bottom: none;
    margin-bottom:0;
}


/* ******* */


a{
    color:#186898;
}



a:hover{
    color:#bc477b;
}

a:active{
    color:orange;
}

.fluid-image{
    width:100%;
}

p{
    margin-bottom:1em;
    margin-top:1em;
}

h3{
    margin-top:1em;
}
/*  Desktop style **** */

@media(min-width: 768px){
    header{
        width:30%
    }
    nav{
        width:60%
    }   
.menu-buttom{
        display:none;
    }    
.main-menu ul{
    display:block;
    border:none;
    position:static;
    width: 100px;
    text-align:right;}
    
    
.main-menu li{
    height:auto;
    padding-top: 5px;
    padding-bottom:5px;
    margin-bottom:0;
    padding-left:0;
    display: inline-block;
    margin-left:2em;}
    
    
    
}