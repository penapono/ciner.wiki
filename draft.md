```
= paginator.render do
  %nav.pagination{"aria-label" => "pager", :role => "navigation"}
    .text-center
      %ul.pagination
        - unless current_page.first?
          %li
            %span.first
              = link_to_unless current_page.first?, t('views.pagination.first').html_safe, url, remote: remote
        - unless current_page.first?
          %li
            %span.prev
              = link_to_unless current_page.first?, t('views.pagination.previous').html_safe, url, rel: 'prev', remote: remote
        - each_page do |page|
          - if page.display_tag?
            %li
              %span{:class => "page#{' active' if page.current?}"}
                = link_to_unless page.current?, page, url, {remote: remote, rel: page.rel}
          - elsif !page.was_truncated?
            %li
              %span.page.gap
                = t('views.pagination.truncate').html_safe
        - unless current_page.out_of_range?
          - unless current_page.last?
            %li
              %span.next
                = link_to_unless current_page.last?, t('views.pagination.next').html_safe, url, rel: 'next', remote: remote
          - unless current_page.last?
            %li
              %span.last
                = link_to_unless current_page.last?, t('views.pagination.last').html_safe, url, remote: remote

```