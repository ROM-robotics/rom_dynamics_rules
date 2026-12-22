## $\color{red}{\text{Markdown အတွက် command line ရေးပုံ စည်းမျဉ်း}}$

- Repo အားလုံးသည် $HOME/Desktop/Git/ ထဲတွင် တည်ရှိပါသည်။

- ဒါကြောင့် command line များ မဖြည့်သွင်းမီ ```cd ~/Desktop/Git/$REPO_ROOT``` သို့သွားဖို့လိုပါသည်။

- ဒါကြောင့် Repo Root  directory အောက်ရှိ markdown file များရှိ python script များ run ပုံကို ပြသရာတွင် copy ကူးပြီး run မှာမို့ ```cd /path/to/Repo_Root``` ပါရမည်။ 
``` bash
cd ~/Desktop/Git/blabla_repo
...
```

- Repo Root  directory အောက်ရှိ  markdown file များတွင် bash, python scripts များပါလာပါ virtual env တည်ဆောက်ခြင်း , gui , cli , test script များဆိုရင် အောက်ပါအတိုင်း ခွဲခြားထားပေးပါ။  python script run ပုံကို ဖေါ်ပြရာတွင် python script များ တွင် gui မပါဝင်ပါက run ရမည့် ပုံစံကို cli , test ဖြင့် ခွဲပြီး ဖေါ်ပြပါ။ 
```bash
cd ~/Desktop/Git/blabla_repo
# create or source virtual env
blabla
```
```bash
# GUI
cd ~/Desktop/Git/blabla_repo
python3 blabla.py
```
```bash
# CLI
cd ~/Desktop/Git/blabla_repo
python3 blabla.py --no-gui
```
```bash
cd ~/Desktop/Git/blabla_repo
python test_blabla.py
```

- Repo Root  directory အောက်ရှိ python script များ run ပုံကို ဖေါ်ပြသည့် markdown ``bash ``` များတွင် 
    - သက်ဆိုင်ရာ virtial environment များကို activate ( လိုအပ်ရင် install ) လုပ်ပြီးမှသာ run ရမည်။
    - ros2 dependencies, အခြား dependencies များနှင့် confict မဖြစ်ရအောင် ```export PYTHONPATH=""``` လဲလုပ်ရမည်။
    - ပထမဆုံး python script မ run မီ သက်ဆိုင်ရာ directory ထဲမှ clear_outputs_directory script run ပေးရမည်။
    - python script များအားလုံး run ပြီးရင် virtual environment ကို deactivate လုပ်ရမည်။

- ဒါတွေက command တွေကို copy ကူးရလွယ်အောင်, environment အရ run ရလွယ်အောင် လုပ်တာဖြစ်ပါတယ်။ 