判断   0   要注意 字符串和数组
非空判断

条件渲染：
在计算属性中使用 reverse() 和 sort() 的时候务必小心!这两个方法将变更原始数组,计算
函数中不应该这么做。请在调用这些方法之前创建一个原数组的副本:
Ap
return numbers.reverse()
+ return [...numbers].reverse()

 
通用国际化：
window['hwit'].i18n.get   
vue2 是 t 和 $t t === window 那个，主要用于取缓存的国际化，$t适用于本地配死的国际化

Vue3 项目记录：
`slot-scope` 已经被废弃，取而代之的是 `v-slot` 指令。使用 `v-slot` 指令时，可以使用 `#` 简写。
而且是用在 template

在 Vue 3 中，你可以使用 `@keydown.enter` 代替 `@keyup.enter.native`，因为 `@keydown.enter` 更符合 Vue 3 的事件绑定语法。

function getColor(v) {
  if (v !== null) {
    addTask.value?.clearValidate('taskColor'); // 清除校验文字   addTask为form的ref
  } else {
  }
}
xui  重置表单的坑
resetForm(ruleOperationLog)   这里传的是变量，而不是字符串
<xui-button @click="resetForm(ruleOperationLog)">{{t1('reset')}}</xui-button>

部分表单重置失效的问题：
const resetForm = formEl => {
  if (!formEl) return;
  formEl.resetFields();
};

表格 虚拟数据要有prop 属性    :prop="item.prop"
<xui-table-column v-for="item in ruleOperationLogColumns"
                            :key="item.prop"
                            :prop="item.prop"
                            :label="item.title"
                            :min-width="item.width"
                            max-width="300"
                            show-overflow-tooltip>
                        </xui-table-column>
                        




