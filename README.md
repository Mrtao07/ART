# ART
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>同行羁绊人格小测试</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
  background:#fff;
  color:#222;
  font-size:18px;
  line-height:1.7;
  padding:32px;
  max-width:820px;
  margin:0 auto;
}
h2{margin-bottom:12px;font-size:22px}
.desc{margin-bottom:24px;color:#444}
.q{margin-bottom:22px}
.opt{margin:8px 0;padding-left:8px}
button{
  margin-top:20px;
  padding:10px 24px;
  font-size:18px;
  cursor:pointer;
}
#result{margin-top:28px;padding:16px;border:1px solid #eee;display:none}
</style>
</head>
<body>
<h2>同行羁绊人格小测试</h2>
<div class="desc">凭第一直觉选择答案，不用反复斟酌，看看你在结伴相处里是什么样的人格。没有对错，只是看看我们和人相伴时内心真实的偏好，一共十题。</div>

<div class="q">
1. 一件事让你烦躁低落时，你更愿意？
<div class="opt"><label><input type="radio" name="q1" value="3"> A. 找信任的人说说，有人陪着就会安心很多</label></div>
<div class="opt"><label><input type="radio" name="q1" value="2"> B. 自己先缓一缓，调整好了再聊天</label></div>
<div class="opt"><label><input type="radio" name="q1" value="1"> C. 投入喜欢的事转移注意力，不太倾诉</label></div>
<div class="opt"><label><input type="radio" name="q1" value="0"> D. 习惯独自消化，不想把坏情绪带给别人</label></div>
</div>

<div class="q">
2. 遇到一个和你节奏很合、相处舒服的人，你会期待？
<div class="opt"><label><input type="radio" name="q2" value="3"> A. 常常分享零碎日常，很多时间都想一起</label></div>
<div class="opt"><label><input type="radio" name="q2" value="2"> B. 有空就结伴，不勉强时时刻刻在线</label></div>
<div class="opt"><label><input type="radio" name="q2" value="1"> C. 保持轻松距离，需要的时候再碰面就好</label></div>
<div class="opt"><label><input type="radio" name="q2" value="0"> D. 礼貌友好，不投入太多情绪期待</label></div>
</div>

<div class="q">
3. 有人一直包容、迁就你的时候，你的第一感受？
<div class="opt"><label><input type="radio" name="q3" value="3"> A. 记在心里，也会下意识想好好回应对方</label></div>
<div class="opt"><label><input type="radio" name="q3" value="2"> B. 觉得温暖，但会留一点分寸</label></div>
<div class="opt"><label><input type="radio" name="q3" value="1"> C. 觉得对方人很好，平常心看待</label></div>
<div class="opt"><label><input type="radio" name="q3" value="0"> D. 会有压力，不太适应过度的热情</label></div>
</div>

<div class="q">
4. 如果你们经常结伴同行，可对方和你的喜好不一样，你会？
<div class="opt"><label><input type="radio" name="q4" value="3"> A. 愿意试着去体验对方喜欢的东西，陪对方一起</label></div>
<div class="opt"><label><input type="radio" name="q4" value="2"> B. 尊重差异，各自喜欢自己的，互不干涉</label></div>
<div class="opt"><label><input type="radio" name="q4" value="1"> C. 没必要勉强迎合，按自己舒服的来</label></div>
<div class="opt"><label><input type="radio" name="q4" value="0"> D. 避开容易有分歧的话题，少讨论这些</label></div>
</div>

<div class="q">
5. 等不到在意的人的消息、也看不到对方上线，你内心？
<div class="opt"><label><input type="radio" name="q5" value="3"> A. 会惦记，忍不住主动问问对方情况</label></div>
<div class="opt"><label><input type="radio" name="q5" value="2"> B. 先等等，太久没回应就不再追问</label></div>
<div class="opt"><label><input type="radio" name="q5" value="1"> C. 不主动打扰，等对方来找自己</label></div>
<div class="opt"><label><input type="radio" name="q5" value="0"> D. 基本没什么感觉，自顾自安排时间</label></div>
</div>

<div class="q">
6. 你们结伴的时候，来了别的人邀请你同行，你会？
<div class="opt"><label><input type="radio" name="q6" value="3"> A. 优先和原本的伙伴一起</label></div>
<div class="opt"><label><input type="radio" name="q6" value="2"> B. 和对方说一声，商量着安排</label></div>
<div class="opt"><label><input type="radio" name="q6" value="1"> C. 哪边更有意思就去哪边</label></div>
<div class="opt"><label><input type="radio" name="q6" value="0"> D. 优先答应后来的人</label></div>
</div>

<div class="q">
7. 聊天的时候，如果对方很接你的话，你会？
<div class="opt"><label><input type="radio" name="q7" value="3"> A. 顺着话题一直延伸，想多聊一会儿</label></div>
<div class="opt"><label><input type="radio" name="q7" value="2"> B. 看对方热度，双向热闹才继续聊</label></div>
<div class="opt"><label><input type="radio" name="q7" value="1"> C. 对方冷淡的话，就及时停下不硬找话</label></div>
<div class="opt"><label><input type="radio" name="q7" value="0"> D. 习惯简短回复，很少主动开启新话题</label></div>
</div>

<div class="q">
8. 你会记住对方随口提过的小事吗？
<div class="opt"><label><input type="radio" name="q8" value="3"> A. 很容易留心，之后还会主动提起</label></div>
<div class="opt"><label><input type="radio" name="q8" value="2"> B. 重要的记得，细碎小事容易忘</label></div>
<div class="opt"><label><input type="radio" name="q8" value="1"> C. 听过就放下，不会特意记着</label></div>
<div class="opt"><label><input type="radio" name="q8" value="0"> D. 不太留意别人随口说的内容</label></div>
</div>

<div class="q">
9. 如果之后很难经常一起结伴，你的想法是？
<div class="opt"><label><input type="radio" name="q9" value="3"> A. 会很舍不得，心里会空一块</label></div>
<div class="opt"><label><input type="radio" name="q9" value="2"> B. 觉得遗憾，但可以接受变化</label></div>
<div class="opt"><label><input type="radio" name="q9" value="1"> C. 慢慢适应，时间久了就习惯了</label></div>
<div class="opt"><label><input type="radio" name="q9" value="0"> D. 本来就没有长久相伴的期待</label></div>
</div>

<div class="q">
10. 当你清楚你和一个人只适合做玩伴，你会？
<div class="opt"><label><input type="radio" name="q10" value="3"> A. 隐隐觉得可惜，悄悄期待还有别的可能</label></div>
<div class="opt"><label><input type="radio" name="q10" value="2"> B. 很知足，现在这样相处就刚刚好</label></div>
<div class="opt"><label><input type="radio" name="q10" value="1"> C. 本来就认定，我们就适合这样</label></div>
<div class="opt"><label><input type="radio" name="q10" value="0"> D. 对自己没有影响，该怎样还是怎样</label></div>
</div>

<button onclick="calc()">提交查看结果</button>
<div id="result"></div>

<script>
function calc(){
  let total=0;
  for(let i=1;i<=10;i++){
    const sel=document.querySelector(`input[name="q${i}"]:checked`);
    if(!sel){alert("请完成全部题目");return;}
    total+=Number(sel.value);
  }
  let name,text;
  if(total>=22){
    name="心有盼兮型";
    text="标签：共情细腻，偏爱专属羁绊\n解析：你很看重独一无二的合拍。认可一个人之后，会不自觉惦记、愿意迁就陪伴，很珍惜和对方共处的时光。对你来说，结伴不只是打发时间，你会悄悄期待这份关系不止于玩伴。";
  }else if(total>=15){
    name="温谨观望型";
    text="标签：温和克制，讲究双向合拍\n解析：待人柔软，懂得顾及别人感受，但自带小心的边界。你不会单方面一头热，习惯观察对方的态度，对方主动，你才敢慢慢靠近。当下一起玩很开心，但不会贸然往前。";
  }else if(total>=8){
    name="清疏自在型";
    text="标签：松弛独立，喜欢舒服距离\n解析：交朋友顺其自然，一起玩很愉快，也愿意释放善意，但不会把期待全放在一个人身上。玩伴就是玩伴，享受陪伴，不渴求偏爱和特殊对待。";
  }else{
    name="淡然疏离型";
    text="标签：情绪自持，不喜亲密捆绑\n解析：习惯独来独往，礼貌客气，不依赖任何人。结伴只是消遣，来去随缘，很少会因为少一个同行的人而失落。";
  }
  document.getElementById("result").innerText=`你的结果：${name}\n\n${text}`;
}
</script>
</body>
</html>
