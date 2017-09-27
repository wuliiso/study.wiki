插件安装：

1.设置（wordpress 4.8.1版）
  
  修改wp-config.php  关闭文章修订版本,自动保存间隔设为10小时  
        define('WP_POST_REVISIONS',false); 
        define('AUTOSAVE_INTERVAL',36000);
 
  修改，设置－〉讨论 ，[默认文章设置]，不允许评论
  
  修改安全性，.htaccess  , index.php 防止直接用url访问网站资源。


2.安装插件

  
   download monitor 1.9.7 ,需修改加载慢的问题（google）  具体方法见附件 1。已下载好jquery-ui.css

   mycred 1.7.9.1 积分管理，会员付费内容，扣积分，管理员后台充积分
      安装扩展功能（addon）- Sell content (销售内容）
      设定，销售内容，发布类型，文章（选 manully select）,这样在文章编辑页面右上角
      可以设定积分点数

   login logout register menu 1.0 在菜单栏上显示 登录/注销等

   user menus 1.1.2 设置登录后用户能看到的菜单, 可在导航上设置登录按钮（可替代 login logout register menu 1.0）

   restrict-content2.2    设置文章和页面的访问权限

   theme my login  6.4.9  使登录界面与主题风格一致 ，不用WP自带的登录界面

                          注意：
                          1. 汉化时，有2个字串放在数据库中，wp_posts表中，post_title字段，Log In , Log Out，改为登录，登出
                          2. 关闭链接到控制台Dashboard和个人信息Profile，位置 includes\class-theme-my-login-template.php
                             找到 public function the_user_links(){ ，注释掉其中的前3行。
                          3. 可以启用“Enable Custom Redirection”重定向 和“Enable Security”安全模块。
                          

   wp acceleration for china 1.5.0 或用google font fix 2.2.1  替换google CDN文件，加快wordpress打开速度

   backwpup.3.4.1 网站备份
  
   post views counter1.2.8  访问统计
   
   wp cerber security 5.1  安全插件 

   Captcha 4.3.6  登录验证码插件 
   
   All in one wp security & firewall 4.2.9  安全插件 (不用了) 

   AG custom admin  自定义管理后台样式  （先不安装）


附件1：

   http://ranlingqi.com/wpdownload-monitor.html
   WordPress插件Download Monitor打开慢的原因及处理办法

   Download Monitor是一个WordPress插件，它提供了一个直观的用户界面用于上传和管理可下载的文件,下载链接可以以简码的形式插入文章,插件自带下载次数统计，下载日志等等诸多功能…

   每次打开都得等半天，今天终于受够它了，打开network，分析下原因，原来是有个css样式文件引用的google地址，耗时1分半最终以超时结束，找到原因就好办了，百度下载下对应的文件，这里我已经上传到服务器了，大家可以直接下载。

   打开wp-content/plugins/download-monitor/includes/admin/class-dlm-admin.php文件找到

   wp_enqueue_style( 'jquery-ui-style', ( is_ssl() ) ?    'https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.2/themes/smoothness/jquery-ui.css' :    'https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.2/themes/smoothness/jquery-ui.css' );

   大约在第353行将google地址替换下

   wp_enqueue_style( 'jquery-ui-style',WP_DLM::get_plugin_url() . '/assets/css/jquery-ui.css'    );
   然后把下载好的文件放在wp-content/plugins/download-monitor/assets/css/文件夹下，打开试试是不是秒开了。

系统配置：


2017-09-22 临时域名网站部署完成
          
           选用Alante1.0.9主题，加快网站上线进度，需要解决的一些问题如下：

2017-09-23 继续完成的工作列表：

一、解决在page和article页头部显示图片：

    1. 以下代码，插在header.php 中的位置，<?php /* Custom Intro */ alante_thinkup_custom_intro(); ?> ，这行代码之前，
       图片地址根据自己的情况做相应修改：

    <div class="custom-header"><img src="http://localhost/wordpress/wp-content/uploads/2017/09/cropped-Chrysanthemum.jpg"     width="100%"          height="200" alt=""></div>

   2. 进一步优化以上代码，增加判断是否主页或首页，如果不是，才执行以上代码，显示出图片:

    <?php if (! (is_front_page() || is_home()))     
     {
       echo '<div class="custom-header">
             <img src="http://localhost/wordpress/wp-content/uploads/2017/09/cropped-Chrysanthemum.jpg" width="100%"              
             height="200" alt=""></div>';
     }
    ?>

    3. 如果要满幅显示，注意图片的大小，推荐为1600 x 200 .

二、主页内容区：
    
    在后台新建一个页面”欢迎主页“，内容可写的图文并茂，放置一些链接，然后在后台-》设置-》阅读，将【首页显示】设为一个静态页面，如”欢迎主页“，
    经测试，页面中的图片是根据屏幕自适应大小的。以后可以根据需要，及时修改这个页面的内容。

    如果希望用户看到最新几条文章，可在sidebar中点击近期文章。

三、foot区的修改：

    自定义->Theme options-> Footer ,样式选为四栏；
    
    在每栏中分别，设置‘小工具’，文本、图像小工具比较适用，如文本小工具可以写公司的地址信息，图像小工具可以加微信号二维码

    最底部的页脚条，代码位置：alante/admin/main/options/04.footer.php ，找到“COPYRIGHT TEXT”，修改其内容。
    改页脚底色， 在style.css，找到[08.FOOTER]这行，#footer,#sub-foooter,和.copyright，修改底色和字体色

四、欢迎条区设置：

    自定义-》Theme Options->Homepage    Call To Action-Intro ,选中，并填写相应标题、内容、按钮链接。

    这个区，是否也可以临时做为最新通知使用？

五、幻灯片区设置：

    自定义-》Theme Options->Homepage　Choose Homepage Slider   点 【Image Slider】按钮，并选择三张图片，设置链接。

六、主页特色区设置：

    自定义-》Theme Options->Homepage（Featured) ,设置3张图片，标题，文字，链接。

七、为快速上线第一版，建议样式设为2栏式，右边栏放置sidebar小工具，如最新文章，分类目录，登录等。
 
    自定义-》Theme Options->Homepage   Homepage Layout　选２栏式

八、编辑必要的页面：

    如公司介绍，联系我们（嵌入百度地图），产品与服务，成功案例，合作伙伴等；
    其它随时间变化的内容以分类文章体现，如公司新闻，会员通知，行业资讯等

九、设置菜单：
    
    这个主题有3个菜单停放区，分别在logo图标的上面，与logo平行的右边，页脚区。
　　
十、安装其它插件，按 "东东网站安装插件readme20170918.txt" 中的说明。

   注意，一定要关闭文章的评论功能，在后台设置-》讨论中关闭。


其它事项，图片的处理和大小，内容方案编写，文章分类，网站使用测试，增加一个’编辑权限‘和一个‘订阅用户’的用户，备份。每项操作，做好文字记录。

十一、‘近期文章’小工具，显示在边栏中时，打开文章日期显示，出现文章标题与日期不在同一水平线上，修改方式：

        找到：wordpress\wp-include\widgets\class-wp-widget-recent-posts.php
        <span class='post-date" style="color:red;margin:20px;line-height:40px"><?php echo get_the_date();?></span>

2017-09-23  

一、怎样在后台注册小工具区，并在前台页面任何位置显示

1.注册新的小工具区，在functions.php中插入以下代码：

register_sidebar( array(
'name'=>'正文底部小工具',
'id'=>'sidebar-3',
'description'=> '显示在正文底部',
'before_widget'=> '<aside id=”%1$s” class=”widget %2$s”>',
'after_widget'=> '<div class=”clear”></div></aside>',
'before_title'=> '<h3 class=”widget-title”><div class=”s-icon”></div>',
'after_title'=> '</h3>',
) );

这时到后台，外观-》小工具，会出现[正议底部小工具]，拖一个日历小工具进去。

2. 编辑page.php模板，在<?php get_footer(); ?> 代码前，插入以下代码：

<?php  echo '<div id=”single-widget”>';?>
<?php dynamic_sidebar('sidebar-3'); ?>
<?php echo '<div class=”clear”></div>';?>
<?php echo '</div>';?>

经过以上2步操作，打开页面时，就能看到底部出现日历。

二、怎样修改wordpress自带的小工具

位置在wp-includes/widgets这个文件夹下，根据自已要求修改

页面	WP_Widget_Pages	                您博客的WordPress页面
日历	WP_Widget_Calendar	        您博客的文章日程表
文章索引模板	WP_Widget_Archives	您博客文章的月度存档
链接	WP_Widget_Links	                您的链接表
功能	WP_Widget_Meta	                登入/登出，管理，Feed 和 WordPress 链接
搜索	WP_Widget_Search	        您博客的搜索框
文本	WP_Widget_Text	                任意文本或HTML
分类目录	WP_Widget_Categories	列表或是下拉菜单的分类目录
最近文章	WP_Widget_Recent_Posts	您博客的最近文章
最新评论	WP_Widget_Recent_Comments	最在侧边栏显示最新评论的列表
RSS	WP_Widget_RSS	                来自任何 RSS 或 Atom feed 的条目
标签云	WP_Widget_Tag_Cloud	        您最常使用的标签云


三、友情链接小工具，在functions.php中加入以下代码，激活友情链接,wordpress默认没打开：

add_filter( 'pre_option_link_manager_enabled', '__return_true' );

四、推荐插件

    Latest Post Shortcode   7.3   在页面中显示近期文章，插入短代码方式

    Insert PHP Code Snippet 1.2.1 在页面或文章中，插入PHP短代码

    Beaver builder plugin 1.10.7 页面设计插件，拖拽方式。配so-widgets-bundle1.9.10小工具集

2017-09-25

五、主题和插件语言包翻译工具：

    poedit2.0.1.rar    pro   
    可以生成wordpress主题下的 po文件，并编译成mo文件
    用它翻译了 alante 主题中的部分英文，zh_CN.mo zh_CN.po ，需放在alante/languages目录下。

    其它需要翻译或校对的插件



   
    
