<p>https://www.onshape.com/  onshape網址</p>

<p>git submodule update --init --recursive  檢視前一版本。</p>

<p>git submodule foreach "(git checkout gh-pages ;git pull)&" 更新至最新版本。</p>
<p>之後使用正常的add commit push即可完成版本更新。</p>

<p>git submodule add -b gh-pages 倉儲https 代號 將該倉儲加入子模組，以代號表示。</p>


`Git Submodule 移除`

    `git rm -fr pear/facebook-php-sdk/`
    `git rm .gitmodules`
    `git commit -m "Remove submodule" -a   (-a會刪光sub)`
    `vi .git/config # 移除 facebook-php-sdk 那兩行`
