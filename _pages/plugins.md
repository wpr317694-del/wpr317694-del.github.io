---
layout: page
title: 插件
permalink: /plugins/
nav: false
description: al-folio v1.x 的精选与内置插件目录
---

`al-folio` `v1.x` 是一个由插件提供运行时功能的起步模板。
本页列出生态目录中收录的插件 (`_data/featured_plugins.yml`).

## 命名约定

- 与主题耦合的插件：
  - 仓库： `al-folio-<feature>`
  - gem/插件 ID： `al_folio_<feature>`
- 可复用插件：
  - 仓库： `al-<feature>` or neutral name
  - gem/plugin id aligned with plugin namespace

第三方非 `al-*` 插件也可以被收录推荐。

## 内置插件

{% assign bundled_plugins = site.data.featured_plugins | where: "status", "bundled" %}

<table>
  <thead>
    <tr>
      <th>名称</th>
      <th>Gem</th>
      <th>插件 ID</th>
      <th>兼容性</th>
      <th>维护者</th>
      <th>Demo</th>
      <th>备注</th>
    </tr>
  </thead>
  <tbody>
    {% for plugin in bundled_plugins %}
      <tr>
        <td>{{ plugin.name }}<br><small><code>{{ plugin.repo_url }}</code></small></td>
        <td><code>{{ plugin.gem_name }}</code></td>
        <td><code>{{ plugin.jekyll_plugin_id }}</code></td>
        <td><code>{{ plugin.compat.al_folio_min }}</code> - <code>{{ plugin.compat.al_folio_max }}</code></td>
        <td>{{ plugin.owner }}</td>
        <td><code>{{ plugin.demo_path }}</code></td>
        <td>{{ plugin.notes }}</td>
      </tr>
    {% endfor %}
  </tbody>
</table>

## 仅推荐插件

{% assign featured_only_plugins = site.data.featured_plugins | where: "status", "featured" %}
{% if featured_only_plugins.size == 0 %}
暂时没有仅推荐的条目。
如希望收录你的插件，请提交 **Plugin Feature Proposal** issue。
{% else %}

<table>
  <thead>
    <tr>
      <th>名称</th>
      <th>Gem</th>
      <th>插件 ID</th>
      <th>兼容性</th>
      <th>维护者</th>
      <th>Demo</th>
      <th>备注</th>
    </tr>
  </thead>
  <tbody>
    {% for plugin in featured_only_plugins %}
      <tr>
        <td>{{ plugin.name }}<br><small><code>{{ plugin.repo_url }}</code></small></td>
        <td><code>{{ plugin.gem_name }}</code></td>
        <td><code>{{ plugin.jekyll_plugin_id }}</code></td>
        <td><code>{{ plugin.compat.al_folio_min }}</code> - <code>{{ plugin.compat.al_folio_max }}</code></td>
        <td>{{ plugin.owner }}</td>
        <td><code>{{ plugin.demo_path }}</code></td>
        <td>{{ plugin.notes }}</td>
      </tr>
    {% endfor %}
  </tbody>
</table>
{% endif %}

## 申请收录插件

1. 在本仓库提交 **Plugin Feature Proposal** issue。
2. 提供插件元数据（仓库地址、gem 名称、插件 ID、兼容性、演示路径、维护者联系方式）。
3. 提交 PR 更新 `_data/featured_plugins.yml`。
4. 如需默认内置到起步模板，请在同一 PR 中包含 `Gemfile` 和 `_config.yml` 的配置改动。

收录推荐与内置是两个独立的维护者决定。
