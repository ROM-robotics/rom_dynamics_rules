- သက်ဆိုင်ရာ project အတွက် repo_root/.rom_docker directory ထဲမှာ Dockerfile နှင့် docker image တည်ဆောက်ပုံ ( repo_root/.rom_docker/01_how_to_build_docker_image.md )ကို ရေးထားပါ။
- project build ရန် သို့မဟုတ် AppImage build ရန်အတွက် repo_root/.rom_docker/02_how_to_build_app.md ဖြင့် instruction များရေးထားပါ။
    - 02_how_to_build_app.md ရေးရာတွင် ```docker run ...``` ဖြင့် app build ဖို့ လုပ်ပါ။
    - roject build binary သို့မဟုတ် AppImage ကို ```mkdir repo_root/build``` ဖြင့် mount ပြီးသုံးပါ။
    - project build or AppImage build ရာတွင် download လုပ်ရမည်ဖြစ်သော artifacts များရှိပါက repo_root/.rom_docker/dl ထဲမှာ download လုပ်ထားပါ။
    - docker run ဖြင့် project build binary or AppImage ထုတ်ဖို့အတွက် repo_root/.rom_docker/dl ကို volume mount ပြီးသုံးပါ။
    - project build binary or AppImage ကို သက်ဆိုင်ရာ build_directory သို့မဟုတ် repo_root/build တွင် ထုတ်ပါ။


- docker image များတွင် user id 1000 ဖြင့် mr_robot တည်ဆောက်ရမည်ဖြစ်ပြီး Desktop/Git ကိုလည်း တည်ဆောက်ရမည်။
