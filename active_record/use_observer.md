# Use Observer

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/24/use-observer/)

**Original Article Date**: 24 Jul 2010

**Original Author**: Wen-Tien Chang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

---------

    class Project < ActiveRecord::Base
      after_create :send_create_notifications

      private
        def send_create_notifications
          self.members.each do |member|
            ProjectMailer.deliver_notification(self, member)
          end
        end
    end

In this example, we use the model callback to send email notifications after creating a project. It would be better to use Observer because the email notification is a subsystem whose functionality is used by other classes.

Refactor
--------

    class Project < ActiveRecord::Base
      # nothing here
    end

    class NotificationObserver < ActiveRecord::Observer
      observe Project

      def after_create(project)
        project.members.each do |member|
          ProjectMailer.deliver_notice(project, member)
        end
      end
    end

Using the Observer, there is no necessary for Project to know about email notification, the NotificationObserver is responsible for sending emails after create a project, it may also sending emails for creating or updating an issue. It's much easier to maintain email notifications in one Observer than some email notification functions distributed over different models.

Updated: thanks @carlosantoniodasilva

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

model, observer
