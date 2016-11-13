This is the information we get in motimate in the logs and this is how we get that information.

```ruby
# frozen_string_literal: true
class MotimateRequestInfo < UsefulLogs::RequestInfo
  # Public: returns the list of fields relevant for a request.
  #
  # Returns an array of symbols for the different fields.
  def self.field_ids
    super.concat(
      %I(
        app_install_id device client_version api_version app_name
        organization user_id employee_number
      )
    )
  end

  def app_install_id
    headers['HTTP_X_APP_INSTALL_IDENTIFIER']
  end

  delegate :device, to: :device_info
  delegate :client_version, to: :device_info

  def api_version
    current_version.to_s
  end

  def app_name
    current_organization.try(:app_name)
  end

  def organization
    current_organization.try(:identifier_name)
  end

  def user_id
    current_user.try(:id)
  end

  def employee_number
    current_user.try(:employee_number)
  end

  private

  def current_user
    controller.try(:current_user)
  end

  def current_organization
    controller.try(:current_organization)
  rescue ActiveRecord::RecordNotFound
    nil
  end

  def current_version
    controller.try(:current_version)
  end

  def device_info
    @device_info ||= DeviceInfo.new(user_agent)
  end
end
```