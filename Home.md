# Laravel ChatBot Package

## Overview

The Laravel ChatBot package is a comprehensive solution for integrating chatbot functionality into Laravel applications. It leverages the power of OpenAI's GPT-4 model to provide intelligent and interactive conversations.

## Installation

To install the Laravel ChatBot package, use the following command:

```bash
composer require halilcosdu/laravel-chatbot
```

## Configuration

After installation, publish the package's configuration file to your application's config directory using the following command:

```bash
php artisan vendor:publish --provider="HalilCosdu\ChatBot\ChatBotServiceProvider"
```

In the published `chatbot.php` configuration file, you can set your OpenAI API key and other settings.

## Usage

The package provides a `ChatBot` class that you can use to interact with the chatbot. This class provides methods for listing threads, creating a thread, retrieving a thread, updating a thread, and deleting a thread.

Here's an example of how to use the `ChatBot` class:

```php
use HalilCosdu\ChatBot\Facades\ChatBot;

// List threads
$threads = ChatBot::listThreads();

// Create a thread
$thread = ChatBot::createThread('Hello, world!');

// Retrieve a thread
$thread = ChatBot::thread($threadId);

// Update a thread
$updatedThread = ChatBot::updateThread('Updated message', $threadId);

// Delete a thread
ChatBot::deleteThread($threadId);
```

## Testing

The package includes a `ChatBotTest` class that you can use as a reference for writing your own tests. The tests use the Pest PHP testing framework and Mockery for mocking.

## Contributing

Contributions are welcome! Please submit a pull request with any enhancements, fixes, or features.

## License

The Laravel ChatBot package is open-source software licensed under the [MIT license](http://opensource.org/licenses/MIT).

## Support

If you encounter any problems or have any questions about this package, please create an issue on the GitHub repository.

## Changelog

For information about the changes in each version of the Laravel ChatBot package, see the [release notes](https://github.com/halilcosdu/laravel-chatbot/releases).

## Authors

- Halil Cosdu - Initial work

## Acknowledgments

- OpenAI for providing the GPT-4 model
- Laravel community for the great framework
- Pest PHP and Mockery for the testing tools