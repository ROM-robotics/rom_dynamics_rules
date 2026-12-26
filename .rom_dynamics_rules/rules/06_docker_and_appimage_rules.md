- သက်ဆိုင်ရာ project အတွက် repo_root/.docker directory ထဲမှာ Dockerfile နှင့် docker image တည်ဆောက်ပုံ ( repo_root/.docker/01_how_to_build_docker_image.md )ကို ရေးထားပါ။

- develop လုပ်ရန်အတွက်  repo_root/.docker/02_how_to_develop.md )ကို ရေးထားပါ။ အဲ့မှာ docker run ဖြင့် image ကို run ပြီး repo_root ကို mount ပါ။ software အတွက် လိုအပ်ရင် အခြား x11 forward, port, gpu, devices များကိုလည်း mount ပါ။  

- project build ရန် သို့မဟုတ် AppImage build ရန်အတွက် repo_root/.docker/03_how_to_build_app.md ဖြင့် instruction များရေးထားပါ။
    - 02_how_to_build_app.md ရေးရာတွင် ```docker run ...``` ဖြင့် app build ဖို့ လုပ်ပါ။
    - roject build binary သို့မဟုတ် AppImage ကို ```mkdir repo_root/build``` ဖြင့် mount ပြီးသုံးပါ။
    - project build or AppImage build ရာတွင် download လုပ်ရမည်ဖြစ်သော artifacts များရှိပါက repo_root/.docker/dl ထဲမှာ download လုပ်ထားပါ။
    - tag အလိုက် download လုပ်ရမည့် version များမတူပါက tag အလိုက် directory ခွဲထားပါ။
    - docker run ဖြင့် project build binary or AppImage ထုတ်ဖို့အတွက် repo_root/.docker/dl ကို volume mount ပြီးသုံးပါ။
    - project build binary or AppImage ကို သက်ဆိုင်ရာ build_directory သို့မဟုတ် repo_root/build တွင် ထုတ်ပါ။
    - docker build တိုင်း ထပ်တလဲလဲ download မလုပ်ရစေရန် လိုအပ်သည်များ ဥပမာ python modules များ၊ cuda wheel ဖိုင်များကို prepare_torch_cache.sh, prep_all_cache.sh တို့ဖြစ့် ကြိုတင် download ရယူထားပါ။
    - markdown မှာလည်း docker build မလုပ်မီ လိုအပ်သည့် download scripts များ run ရန် ထည့်သွင်းတင်ပြပါ။


- docker image များတွင် user id 1000 ဖြင့် mr_robot တည်ဆောက်ရမည်ဖြစ်ပြီး Desktop/Git ကိုလည်း တည်ဆောက်ရမည်။

- image build, app build ဖို့ အတွက် script များရေးသားရာတွင် repo_root/.docker/ ထဲတွင် အောက်ပါအမည်များဖြင့်ရေးသားနိုင်သည်။ docker image build ရန် 
    - build_image_android_xx.sh
    - build_image_ubuntu_22.sh
    - build_image_ubuntu_24.sh
    - build_image_ubuntu_26.sh
- docker run ဖြင့် app ကို build ရန်အတွက် အောက်ပါ script များရေးသားနိုင်သည်။
    - build_app_android_xx.sh
    - build_app_ubuntu_22.sh
    - build_app_ubuntu_24.sh
    - build_app_ubuntu_26.sh
- docker images များသည် ```romrobotics/repo_name+'_builder'+:(android, ubuntu22, ubuntu24, ubuntu26) tag name ```များဖြစ်ရမည်။

- windows build များ / ios build များအတွက် သက်ဆိုင်ရာ scripts, download folder များသည်
    - repo_root/window_build
    - repo_root/ios_build 
    တွင်ရှိရမည်။
    
- window, ios build များမှ လွဲ၍ ကျန်သော ubuntu build ,andriod build များသည် container ကို အသုံးပြုရမည်။
- window , ios build များအတွက် သက်ဆိုင်ရာ operating system များပေါ်တွင် build မည်။

