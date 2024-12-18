const render = (type, row, common, value, col) => {
  // 下层指标值 style="width: 135px;white-space: nowrap;overflow: hidden;text-overflow: ellipsis;"
  if (value && row.description) {
    return `<div class="tree_node_text tree_node_text_bottom" >${value}</div>
    <span attr-id="${row.id}" attr-title="${
      row.description || ''
    }" class="mark-icon" onMouseenter="setTimeout(fn(event), 0);" onMouseleave="setTimeout(fn2(event), 0)"
         style="color: #fff;font-weight: bold; font-size: 14px;height: 13px;width: 13px;border-radius: 50%;display: inline-block;text-align: center;line-height: 16px;background: #8d8d8d;margin-left: 5px;position: absolute;top: 8px;right: 12px;opacity: 1;">!</span>`;
  } else {
    return `<div class="tree_node_text tree_node_text_bottom" >${value}</div>`;
  }
};

const tooltip = (e, row) => {
  const el = e.target;
  const content = `<span class="inner">${row.description}</span>`;
  showTooltip({
    el,
    content,
    enableHTML: true, // 注意！！！开启 html 渲染，要杜绝传入用户自定义的 html，否则会有XSS 风险
    props: {
      popperClass: 'my-popper'
    }
  });
};
const closeTooltip = ev => {
  // 参数100表示延迟100ms
  hideTooltip(100);
};
function fn(e) {
  const el = window.event?.target;
  const description = el.getAttribute('attr-title');
  tooltip(window.event, { description });
}
function fn2(e) {
  const el = window.event?.target;
  closeTooltip(el);
}
onMounted(() => {
  window.fn = fn;
  window.fn2 = fn2;
});