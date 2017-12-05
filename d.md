<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<style>
    #video-youtube{
        position: absolute;
        width: 97%;
        height: calc(100% - 340px);
        z-index: 10000;
    }
</style>
<div id="video-youtube">
    <iframe class="iframe-youtube" src="https://www.youtube.com/embed/Uj-tWjt1qd0" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe>
</div>
    <section class="vbox">
        <section class="w-f-md">
            <section class="hbox stretch bg-black dker">
                <!-- side content -->
                <aside class="col-sm-5 no-padder" id="sidebar">
                    <section class="vbox animated fadeInUp">
                        <section class="scrollable">
                            <div class="m-t-n-xxs item pos-rlt" id="top-album">


                            </div>
                            <ul id="list-album-player" class="list-group list-group-lg no-radius no-border no-bg m-t-n-xxs m-b-none auto">

                            </ul>
                        </section>
                    </section>
                </aside>
                <!-- / side content -->
                <section class="col-sm-4 no-padder bg">
                    <section class="vbox">
                        <section class="scrollable hover">
                            <ul id="list-album" class="list-group list-group-lg no-bg auto m-b-none m-t-n-xxs">

                            </ul>
                        </section>
                    </section>
                </section>
            </section>
        </section>
    </section>
    <a href="#" class="hide nav-off-screen-block" data-toggle="class:nav-off-screen,open" data-target="#nav,html"></a>
<script>
    function getTemplateAlbumLeft(item){
        return "<li class=\"list-group-item clearfix\">\n"+
            "                                    <a  class=\"jp-play-me pull-right m-t-sm m-l text-md\">\n"+
            "                                        <i class=\"icon-control-play text\"></i>\n"+
            "                                        <i class=\"icon-control-pause text-active\"></i>\n"+
            "                                    </a>\n"+
            "                                    <a href=\"#\" class=\"pull-left thumb-sm m-r\">\n"+
            "                                        <img src=\"http://localhost:8080/resources/music/images/album/"+item.poster+"\" alt=\"...\">\n"+
            "                                    </a>\n"+
            "                                    <a class=\"clear\" href=\"#\">\n"+
            "                                        <span class=\"block text-ellipsis\">"+item.name+"</span>\n"+
            "                                        <small class=\"text-muted\"></small>\n"+
            "                                    </a>\n"+
            "                                </li>"
    }
    function getTemplateSongInAlbum(item,i) {
        var id=item.hostMovieId;
    return "<li class='list-group-item'>"+
        "<div class='pull-right m-l'>"+
        "<a href='#' class='m-r-sm'><i class='icon-cloud-download'></i></a>"+
        "<a href='#' class='m-r-sm'><i class='icon-plus'></i></a>"+
        "<a href='#'><i class='icon-close'></i></a>"+
        "</div>"+
        " <a  onclick='addPlayer("+i+")' class='jp-play-me m-r-sm pull-left'>"+
        "<i class='icon-control-play text'></i>"+
        "<i class='icon-control-pause text-active'></i>"+
        " </a>"+
        " <div class='clear text-ellipsis'>"+
        " <span>"+item.name+"</span>"+
        " <span class='text-muted'> -- 04:35</span>"+
        " </div>"+
        " </li>";
    }
    function getTempleteTopAlbum(item){
        return "<div class='top text-right'>"+
            " <span class='musicbar animate bg-success bg-empty inline m-r-lg m-t' style='width:25px;height:30px'>"+
        "  <span class='bar1 a3 lter'></span>"+
        "  <span class='bar2 a5 lt'></span>"+
        "  <span class='bar3 a1 bg'></span>"+
        " <span class='bar4 a4 dk'></span>"+
        "  <span class='bar5 a2 dker'></span>"+
        " </span>"+
        " </div>"+
        "<div class='bottom gd bg-info wrapper-lg'>"+
        "<span class='h2 font-thin'>"+item.name+"</span>"+
        "</div>"+
        "<img style='height:300px' class='img-full' src='http://localhost:8080/resources/music/images/album/"+item.poster+"' alt='...'>";
    }
    function listAlbumPlayer() {
        $.ajax({
            url: "http://localhost:8080/apitest/album-top",
            type: "get",
            dataType: 'json',
            data: {},
            success: function (result) {
                for (var i = 0; i < result.length; i++) {
                    $("#list-album").append(getTemplateAlbumLeft(result[i]))
                }

            }
        });
    }
    function AlbumTop() {
        $.ajax({
            url: "http://localhost:8080/apitest/album/1",
            type: "get",
            dataType: 'json',
            data: {},
            success: function (result) {
                    $("#top-album").append(getTempleteTopAlbum(result))
            }
        });
    }
    function listSongPlayer() {
        $.ajax({
            url: "http://localhost:8080/apitest/music-top",
            type: "get",
            dataType: 'json',
            success: function (result) {
                listPlayer=[];
                for (var i = 0; i < result.length; i++) {
                    $("#list-album-player").append(getTemplateSongInAlbum(result[i],i))
                    listPlayer.push(result[i].hostMovieId);
                }
            }
        });
    }
    listAlbumPlayer();
    listSongPlayer();
    AlbumTop();
</script>
</body>
</html>
