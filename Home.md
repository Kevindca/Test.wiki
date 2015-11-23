/****************************/
/** Preloader **/
/****************************/
.preloader {
	background: none repeat scroll 0 0 #793d93;
	position: fixed;
	z-index: 9999;
	height: 100%;
	width: 100%;
	overflow:hidden!important;
}
.status {
	background: url("../img/qemlogo/logovolant.gif") no-repeat scroll 50% 0 / 150px auto rgba(37, 0, 59, 0);
    float: none;
    height: 404px;
    left: 0;
    margin: 0 auto;
    opacity: 1;
    overflow-y: hidden;
    position: absolute;
    text-align: center;
    top: 40%;
    width: 100%;
    z-index: 111;
    right: 0;

}
.status.span {
    color: #c883fc;
	display: block;
	font-size: 1em;
	font-weight: 300;
	height: 72px;
	left: 0;
	letter-spacing: 0.25em;
	opacity: 0;
	filter: alpha(opacity=0);
	position: absolute;
	text-align: center;
	text-transform: uppercase;
	top: 10px;
	width: 200px;
	right: 0;
	margin: 0 auto;
}
/*debut de l'insert*/
/*credits: http://codepen.io/metinmete/pen/LEedQr*/

@import url(http://fonts.googleapis.com/css?family=Ubuntu:300,500&subset=latin,latin-ext);


.content-4 {
    font-family: 'Ubuntu', sans-serif;
    color: #fff;
    font-weight: 300;
    font-size: 12px;
    padding: 0;
    margin: 0;
    min-height: 100%;
    height: 100%;
		width: 100%;
    height: 23%;
    display: table;
    text-align: center;
}

.content-4 div {
    display: table-cell;
    vertical-align: middle;
}

.content-4 {
}

.loading {
    display: inline-block;
    border: 0 solid rgba(255, 255, 255, .25);
    -webkit-border-radius: 50%;
    -moz-border-radius: 50%;
    -ms-border-radius: 50%;
    -o-border-radius: 50%;
    border-radius: 50%;
}

.loading:before {
    content: '';
    display: block;
    border: 0 solid transparent;
    border-top-color: rgba(255, 255, 255, .5);
    -webkit-border-radius: 50%;
    -moz-border-radius: 50%;
    -ms-border-radius: 50%;
    -o-border-radius: 50%;
    border-radius: 50%;
    -webkit-animation: loading 1s ease infinite;
    -moz-animation: loading 1s ease infinite;
    -ms-animation: loading 1s ease infinite;
    -o-animation: loading 1s ease infinite;
    animation: loading 1s ease infinite;
}

/***************************************/
/*				 LOADING			   */
/***************************************/
.loading-48 {
    width: 400px;
    height: 400px;
    border-width: 20px;
}

.loading-48:before {
    width: 400px;
    height: 400px;
    border-width: 20px;
    margin: -20px 0 0 -20px;
}

@-webkit-keyframes loading {
    100% {
        -webkit-transform: rotate(360deg);
    }
}

@-moz-keyframes loading {
    100% {
        -webkit-transform: rotate(360deg);
    }
}

@-ms-keyframes loading {
    100% {
        -webkit-transform: rotate(360deg);
    }
}

@-o-keyframes loading {
    100% {
        -webkit-transform: rotate(360deg);
    }
}

@keyframes loading {
    100% {
        transform: rotate(360deg);
    }
}/* fin de l'insert*/
.event-download-social-link.section-padding{
	padding-top:0;
}

.nopadding {
	padding: 0;
}
.inner {
	padding-top: 28%;
}
hr {
	width: 8%;
	border: 1px solid #999999;
	margin:0 auto;
}
.align-center {
	margin: 0 auto;
	overflow: hidden;
	display: block;
	clear: both;
	text-align: -moz-center;
	float: none;
}