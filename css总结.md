vue3 xui表单禁用后， 切换组件会导致禁用的表单背景色变白， 下面是解决方案
::v-deep .xui4-input.is-disabled .xui4-input__inner {
  background-color: var(--xui-input-color-background-disabled) !important;
}


::v-deep  连接自定义的类 要连在一起，  原来的不用
::v-deep.file-export {
  margin: 0 10px;
}

::v-deep .xui4-toolbar-title-text {
  border-left: 6px solid #00b4e0;
  display: inline-block;
  line-height: 16px;
  height: 16px;
  margin-top: 10px;
  padding-left: 10px;
}
